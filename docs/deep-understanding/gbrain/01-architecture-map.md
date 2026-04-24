# 01 — Architecture Map: GBrain

## High-Level Architecture

```mermaid
graph TB
    subgraph "User / Agent Interfaces"
        CLI["CLI\nsrc/cli.ts\ngbrain <cmd>"]
        MCP["MCP Server\nsrc/mcp/server.ts\ngbrain serve"]
        LIB["Library API\nsrc/core/index.ts\nimport {BrainEngine}"]
    end

    subgraph "Contract Layer"
        OPS["operations.ts\n~41 typed operations\nCLI + MCP + Subagent"]
    end

    subgraph "Engine Factory"
        EF["engine-factory.ts\nDynamic import\nbased on config"]
        PG["postgres-engine.ts\nPostgres + pgvector\n(Supabase / self-hosted)"]
        PGL["pglite-engine.ts\nEmbedded Postgres WASM\n(zero-config, laptop)"]
    end

    subgraph "Search Pipeline"
        HS["hybrid.ts\nRRF fusion"]
        INT["intent.ts\nZero-cost classifier"]
        EXP["expansion.ts\nMulti-query via Haiku"]
        EMB["embedding.ts\nOpenAI 1536-dim"]
        DED["dedup.ts\nSource-aware dedup"]
    end

    subgraph "Ingest Pipeline"
        IMP["import-file.ts\nparse→hash→chunk→embed→DB"]
        MKD["markdown.ts\nFrontmatter + body split"]
        CHK["chunkers/\nrecursive (primary)"]
    end

    subgraph "Minions (Job Queue)"
        MQ["queue.ts\nMinionQueue\nsubmit/claim/complete"]
        MW["worker.ts\nMinionWorker\nhandler registry"]
        SUB["handlers/subagent.ts\nLLM loop\ncrash-resumable"]
        SHE["handlers/shell.ts\nShell jobs\nenv-allowlist"]
        AGG["handlers/subagent-aggregator.ts\nFan-out aggregation"]
        BAL["tools/brain-allowlist.ts\n11-tool allowlist"]
    end

    subgraph "Storage Backends"
        PGDB["PostgreSQL\n+ pgvector\n+ pg_trgm"]
        PGLITE["PGLite WASM\n(Postgres 17.5)"]
        S3["S3 / Supabase\nFile storage"]
    end

    subgraph "External APIs"
        OAI["OpenAI API\ntext-embedding-3-large"]
        ANT["Anthropic API\nClaude (subagents)"]
    end

    CLI --> OPS
    MCP --> OPS
    LIB --> OPS
    OPS --> EF
    EF --> PG
    EF --> PGL
    PG --> PGDB
    PGL --> PGLITE
    OPS --> HS
    HS --> INT
    HS --> EXP
    HS --> EMB
    HS --> DED
    EMB --> OAI
    EXP --> ANT
    OPS --> IMP
    IMP --> MKD
    IMP --> CHK
    IMP --> EMB
    OPS --> MQ
    MQ --> MW
    MW --> SUB
    MW --> SHE
    MW --> AGG
    SUB --> BAL
    SUB --> ANT
    OPS --> S3
```

## Runtime Components

| Component | Process | Lifecycle |
|-----------|---------|----------|
| `gbrain <cmd>` | Single-shot CLI process | Spawns, connects engine, runs, disconnects |
| `gbrain serve` | Long-running MCP server | stdio loop, never disconnects |
| `gbrain jobs work` | Long-running worker daemon | Polling loop, SIGTERM graceful drain |
| `gbrain autopilot` | Long-running cron daemon | Loops on interval, can self-install |
| PGLite engine | In-process WASM | Single-writer, co-located with CLI |
| Postgres engine | Remote Postgres | Connection pool (postgres.js), pooled |

## Key Modules/Packages/Directories

```
src/
├── cli.ts                  ENTRYPOINT: CLI dispatcher
├── core/
│   ├── operations.ts       CONTRACT: Single source of truth
│   ├── engine.ts           INTERFACE: BrainEngine (40 methods)
│   ├── engine-factory.ts   FACTORY: Dynamic PGLite/Postgres selection
│   ├── types.ts            TYPES: Page, Chunk, SearchResult, Link...
│   ├── config.ts           CONFIG: ~/.gbrain/config.json + env
│   ├── import-file.ts      INGEST: parse→chunk→embed→DB
│   ├── markdown.ts         PARSE: Frontmatter + body
│   ├── embedding.ts        EMBED: OpenAI batch + retry
│   ├── cycle.ts            MAINTENANCE: 6-phase overnight cycle
│   ├── progress.ts         PROGRESS: Stderr reporter (all bulk ops)
│   ├── migrate.ts          MIGRATIONS: SQL DDL runner + MIGRATIONS array
│   ├── search/             SEARCH: hybrid, intent, expansion, dedup
│   ├── chunkers/           CHUNK: recursive (primary), semantic, llm
│   ├── minions/            JOBS: queue, worker, handlers, tools
│   └── output/             WRITE: writer, validators, slug-registry
├── commands/               CLI-ONLY: init, sync, doctor, jobs, agent...
└── mcp/
    ├── server.ts           MCP: stdio server (generated from ops)
    └── tool-defs.ts        SHARED: MCP + subagent schema builder
```

## Control Flow

### CLI Request Path

```
argv
  → parseGlobalFlags()         # strip --quiet / --progress-json
  → command lookup (cliOps Map or CLI_ONLY set)
  → connectEngine()            # loadConfig() → createEngine() → connect()
  → makeContext(engine)        # sets remote: false
  → op.handler(ctx, params)
  → formatResult()
  → engine.disconnect()
```

### MCP Request Path

```
stdio (MCP protocol)
  → @modelcontextprotocol/sdk
  → ListToolsRequest: buildToolDefs(operations) → tool schema JSON
  → CallToolRequest:
      → validateParams(op, params)
      → buildContext(engine, {remote: true})
      → op.handler(ctx, params)
      → JSON.stringify(result) → MCP response
```

### Subagent Request Path (Minions)

```
gbrain agent run <prompt>
  → jobs.submit('subagent', data, opts, {allowProtectedSubmit: true})
  → gbrain jobs work (daemon)
      → MinionWorker.claim() → SELECT FOR UPDATE SKIP LOCKED
      → MinionWorker.execute(job)
          → makeSubagentHandler({engine, client}) 
          → LLM loop:
              acquireLease → LLM call → releaseLease
              → persist subagent_messages
              → dispatch tools → persist subagent_tool_executions
              → rebuild next message array
              → repeat until stop_reason ≠ tool_use
```

## Data Flow

### Write (put_page / import)

```
markdown content
  → parseMarkdown()          # type, title, compiled_truth, timeline, frontmatter, tags
  → SHA256 hash (all fields) # dedup guard
  → chunkText(compiled_truth, timeline)  # recursive chunker
  → embedBatch(chunks)       # OpenAI batch (optional)
  → engine.transaction():
      putPage(slug, pageInput)          # pages table
      reconcile tags                    # tags table
      upsertChunks(slug, chunks)        # content_chunks table
      create page_version (if update)   # page_versions table
  → auto-link post-hook (CLI only):
      extractPageLinks(content)
      extractEntityRefs(content)
      addLinksBatch() / removeLink()    # links table reconciliation
```

### Read (query / search)

```
query string
  → autoDetectDetail()       # zero-cost intent classifier
  → expandQuery() if enabled # Claude Haiku → 3-5 query variants (optional)
  → embed(query variants)    # OpenAI embedding (optional)
  → engine.searchKeyword()   # tsvector GIN index
  → engine.searchVector()    # hnsw vector index
  → rrfFusion()              # reciprocal rank fusion + normalize + compiled_truth boost
  → cosineReScore()          # 0.7*rrf + 0.3*cosine blend
  → getBacklinkCounts()      # ONE query for entire result set
  → applyBacklinkBoost()     # logarithmic score amplification
  → dedupResults()           # source-aware, max-per-page, cosine threshold
  → slice(offset, limit)     # pagination
```

## Startup Path / Entrypoints

### Binary startup

```bash
# Development
bun src/cli.ts <args>

# Production (compiled single binary)
bin/gbrain <args>  # bun build --compile
```

### Startup sequence

1. `main()` in `src/cli.ts`
2. `parseGlobalFlags(argv)` strips `--quiet`, `--progress-json`, `--progress-interval`
3. `setCliOptions(cliOpts)` sets singleton for downstream consumers
4. Command lookup: shared ops (`cliOps` Map) or CLI-only Set
5. For DB commands: `connectEngine()` → `loadConfig()` → `createEngine()` → `engine.connect()`
6. `makeContext(engine, params)` builds `OperationContext` with `remote: false`
7. `op.handler(ctx, params)` executes
8. `engine.disconnect()` in finally block

### MCP server startup

```bash
gbrain serve
```
1. `connectEngine()` (same as CLI)
2. `startMcpServer(engine)` → SDK Server creation
3. `StdioServerTransport` connected → blocks on stdio

## Important Configuration Files

| File | Location | Purpose |
|------|----------|---------|
| Brain config | `~/.gbrain/config.json` | Engine type, DB URL/path, API keys |
| Env vars | shell env | `GBRAIN_DATABASE_URL`, `DATABASE_URL`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` |
| Schema | `src/schema.sql` | DDL source of truth (generates schema-embedded.ts) |
| Skills | `skills/RESOLVER.md` | Agent routing table |
| Bun config | `bunfig.toml` | Test configuration |
| TypeScript | `tsconfig.json` | Compiler options |

## Dependency Graph at Subsystem Level

```
operations.ts
  ├── engine.ts (interface)
  │   ├── pglite-engine.ts
  │   └── postgres-engine.ts
  ├── search/hybrid.ts
  │   ├── embedding.ts → OpenAI
  │   ├── search/intent.ts
  │   ├── search/expansion.ts → Anthropic
  │   └── search/dedup.ts
  ├── import-file.ts
  │   ├── markdown.ts
  │   ├── chunkers/recursive.ts
  │   └── embedding.ts
  ├── link-extraction.ts
  └── minions/queue.ts
      ├── minions/worker.ts
      │   ├── handlers/subagent.ts
      │   │   ├── tools/brain-allowlist.ts → operations.ts (circular via handler)
      │   │   ├── rate-leases.ts
      │   │   └── Anthropic SDK
      │   └── handlers/shell.ts
      └── minions/types.ts

cli.ts
  ├── operations.ts (shared ops)
  └── commands/* (CLI-only)

mcp/server.ts
  ├── operations.ts
  └── mcp/tool-defs.ts
```

## Where State Lives

| State | Location | Access |
|-------|----------|--------|
| Brain content (pages, chunks, embeddings) | `pages`, `content_chunks` tables | engine.getPage(), searchVector() |
| Knowledge graph (links, timeline, tags) | `links`, `timeline_entries`, `tags` tables | engine.getLinks(), traverseGraph() |
| Raw API sidecars | `raw_data` table | engine.getRawData() |
| Version history | `page_versions` table | engine.getVersions() |
| Job queue state | `minion_jobs` table | MinionQueue.getJob() |
| LLM conversation turns | `subagent_messages`, `subagent_tool_executions` tables | Subagent handler |
| Rate leases | `subagent_rate_leases` (or `rate_leases`) table | rate-leases.ts |
| Cycle lock | `gbrain_cycle_locks` table | cycle.ts |
| Access tokens | `access_tokens` table | auth.ts |
| Brain config | `~/.gbrain/config.json` | config.ts |
| Schema version | `config` table (`key='version'`) | migrate.ts |
| Sync state | `~/.gbrain/sync-failures.jsonl` | sync command |
| Shell audit | `~/.gbrain/audit/shell-jobs-YYYY-Www.jsonl` | shell-audit.ts |
| Subagent audit | `~/.gbrain/audit/subagent-jobs-YYYY-Www.jsonl` | subagent-audit.ts |
| Upgrade errors | `~/.gbrain/upgrade-errors.jsonl` | upgrade.ts |

## Where Prompts/Instructions/Rules/Skills Live

| Location | Content | Consumer |
|----------|---------|---------|
| `skills/RESOLVER.md` | Routing rules: which skill for which task | LLM agent (read at session start) |
| `skills/*/SKILL.md` | 26 individual skill workflows | LLM agent (invoked per task) |
| `skills/conventions/` | Cross-cutting quality rules | All brain-writing skills |
| `skills/_brain-filing-rules.md` | Where to file different content | All brain-writing skills |
| `skills/_output-rules.md` | Output quality standards | All brain-writing skills |
| `skills/migrations/*.md` | Per-version upgrade instructions | Auto-update agent (Section 17) |
| `templates/` | SOUL.md, USER.md, ACCESS_POLICY.md | soul-audit skill |
| `src/core/minions/handlers/subagent.ts:57` | `DEFAULT_SYSTEM` prompt | All subagent jobs |
| `eval/data/world-v1/` | Fictional evaluation fixtures | `gbrain eval` harness |

## Where Tool Integrations Happen

| Integration | File | Mechanism |
|-------------|------|-----------|
| OpenAI embeddings | `src/core/embedding.ts` | `openai.embeddings.create()` |
| Anthropic LLM loop | `src/core/minions/handlers/subagent.ts` | `client.messages.create()` |
| Anthropic expansion | `src/core/search/expansion.ts` | `client.messages.create()` (Haiku) |
| MCP protocol | `src/mcp/server.ts` | `@modelcontextprotocol/sdk` stdio |
| S3 file storage | `src/core/storage/s3.ts` | `@aws-sdk/client-s3` |
| Supabase storage | `src/core/storage/supabase.ts` | Supabase REST API |
| Groq transcription | `src/core/transcription.ts` | Groq Whisper API |
| GitHub API | `src/commands/check-update.ts` | GitHub releases API (version check) |
| X/Twitter API | `src/core/resolvers/builtin/x-api/` | X API v2 |

## Where Memory/Context is Persisted or Derived

| Memory Type | Mechanism |
|-------------|-----------|
| Long-term factual memory | `pages` table: compiled_truth + timeline |
| Semantic memory | `content_chunks.embedding` (1536-dim vectors) |
| Relational memory | `links` table (typed knowledge graph) |
| Temporal memory | `timeline_entries` table (structured date events) |
| LLM working memory | `subagent_messages` + `subagent_tool_executions` (per-job) |
| Subagent scratchpad | `wiki/agents/<id>/` namespace in pages table |
| Audit trail | `ingest_log`, shell/subagent JSONL audit files |
| Version history | `page_versions` table |
| Search index | `search_vector` tsvector (trigger-maintained), `embedding` hnsw index |

## Where Human Control Points Exist

| Control Point | Mechanism |
|---------------|-----------|
| CLI commands | All 50+ `gbrain` commands |
| `gbrain doctor` | Health check + fix suggestions |
| `gbrain doctor --fix` | Auto-fix DRY violations in skills |
| `gbrain jobs cancel <id>` | Cancel any running/queued job |
| `gbrain jobs work` | Start/stop the worker daemon |
| `OperationContext.dryRun` | Preview mode for all mutating ops |
| `GBRAIN_ALLOW_SHELL_JOBS=1` | Explicit opt-in for shell job execution |
| `access_tokens` table | Revoke MCP access tokens |
| `gbrain apply-migrations --yes` | Manual migration confirmation |
| `gbrain migrate --to pglite` | Emergency engine migration |
| `skills/*.md` | Human-editable agent instructions |
