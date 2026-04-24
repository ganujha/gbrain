# GBrain Raw Findings

## Repo map

```
gbrain/
├── src/
│   ├── cli.ts                      # Entrypoint: CLI dispatcher (580 LOC)
│   ├── version.ts                  # VERSION constant
│   ├── schema.sql                  # Full Postgres + pgvector DDL (source of truth)
│   ├── core/
│   │   ├── operations.ts           # CONTRACT-FIRST: ~41 operations, CLI+MCP generated from here
│   │   ├── engine.ts               # BrainEngine interface (pluggable backend)
│   │   ├── engine-factory.ts       # Dynamic import by config ('pglite' | 'postgres')
│   │   ├── pglite-engine.ts        # PGLite WASM Postgres implementation (~40 BrainEngine methods)
│   │   ├── postgres-engine.ts      # Postgres+pgvector implementation (Supabase/self-hosted)
│   │   ├── pglite-schema.ts        # PGLite-specific DDL (pgvector, pg_trgm, triggers)
│   │   ├── pglite-lock.ts          # File-based process lock for PGLite
│   │   ├── config.ts               # Config loading (~/.gbrain/config.json + env vars)
│   │   ├── types.ts                # Core TypeScript types (Page, Chunk, SearchResult, etc.)
│   │   ├── db.ts                   # Postgres connection management (postgres.js)
│   │   ├── markdown.ts             # Frontmatter parsing + body splitter
│   │   ├── import-file.ts          # importFromContent: parse → hash → embed → DB
│   │   ├── embedding.ts            # OpenAI text-embedding-3-large, batch, retry, backoff
│   │   ├── sync.ts                 # Pure sync functions (manifest parsing, filtering)
│   │   ├── storage.ts              # Pluggable storage interface (S3/Supabase/local)
│   │   ├── migrate.ts              # Schema migration runner + MIGRATIONS array
│   │   ├── cycle.ts                # runCycle: 6-phase brain maintenance (dream/autopilot)
│   │   ├── progress.ts             # Shared bulk-action progress reporter (stderr only)
│   │   ├── cli-options.ts          # Global CLI flag parser (--quiet / --progress-json)
│   │   ├── link-extraction.ts      # Graph layer: extract links/timeline from markdown
│   │   ├── check-resolvable.ts     # Skill validation (reachability/MECE/DRY)
│   │   ├── dry-fix.ts              # Auto-fix DRY violations in skills
│   │   ├── repo-root.ts            # findRepoRoot() for skill tree discovery
│   │   ├── backoff.ts              # Adaptive load-aware throttling
│   │   ├── fail-improve.ts         # Deterministic-first, LLM-fallback retry loop
│   │   ├── transcription.ts        # Audio: Groq Whisper + OpenAI fallback
│   │   ├── enrichment-service.ts   # Entity slug generation, tier escalation
│   │   ├── data-research.ts        # Recipe validation, MRR/ARR extraction
│   │   ├── utils.ts                # parseEmbedding, tryParseEmbedding
│   │   ├── yaml-lite.ts            # Lightweight YAML parser
│   │   ├── file-resolver.ts        # File resolution: local → .redirect.yaml → .supabase
│   │   ├── source-resolver.ts      # Multi-source slug resolution
│   │   ├── preferences.ts          # User preferences
│   │   ├── supabase-admin.ts       # Supabase admin API
│   │   ├── schema-embedded.ts      # AUTO-GENERATED from schema.sql
│   │   ├── index.ts                # Public exports for library consumers
│   │   ├── chunkers/
│   │   │   ├── recursive.ts        # Recursive text chunker (primary)
│   │   │   ├── semantic.ts         # Semantic chunker
│   │   │   └── llm.ts              # LLM-guided chunker
│   │   ├── search/
│   │   │   ├── hybrid.ts           # Hybrid search: vector + keyword + RRF + boost + dedup
│   │   │   ├── intent.ts           # Query intent classifier (zero LLM cost)
│   │   │   ├── expansion.ts        # Multi-query expansion via Claude Haiku
│   │   │   ├── dedup.ts            # Source-aware dedup + compiled truth guarantee
│   │   │   ├── keyword.ts          # Keyword (tsvector) search wrapper
│   │   │   ├── vector.ts           # Vector search wrapper
│   │   │   └── eval.ts             # Retrieval eval harness (P@k, R@k, MRR, nDCG@k)
│   │   ├── minions/
│   │   │   ├── queue.ts            # MinionQueue: submit, claim, complete, fail
│   │   │   ├── worker.ts           # MinionWorker: handler registry, lock renewal
│   │   │   ├── types.ts            # MinionJob, MinionJobInput, MinionHandler
│   │   │   ├── backoff.ts          # Job-level exponential backoff
│   │   │   ├── rate-leases.ts      # Concurrency cap (DB-backed, advisory locks)
│   │   │   ├── protected-names.ts  # PROTECTED_JOB_NAMES (shell, subagent, etc.)
│   │   │   ├── attachments.ts      # Attachment validation
│   │   │   ├── quiet-hours.ts      # Job scheduling quiet hours
│   │   │   ├── stagger.ts          # Job submission staggering
│   │   │   ├── wait-for-completion.ts  # Poll-until-terminal helper
│   │   │   ├── transcript.ts       # Render subagent messages to markdown
│   │   │   ├── plugin-loader.ts    # GBRAIN_PLUGIN_PATH discovery
│   │   │   ├── index.ts            # Public Minions exports
│   │   │   ├── handlers/
│   │   │   │   ├── shell.ts        # Shell job handler (env allowlist, SIGTERM→SIGKILL)
│   │   │   │   ├── shell-audit.ts  # Per-submission JSONL audit trail
│   │   │   │   ├── subagent.ts     # LLM-loop handler (Anthropic API, crash-resumable)
│   │   │   │   ├── subagent-aggregator.ts  # Aggregator: waits for all children
│   │   │   │   └── subagent-audit.ts       # JSONL audit for subagent jobs
│   │   │   └── tools/
│   │   │       └── brain-allowlist.ts      # 11-name allowlist for subagent tools
│   │   ├── output/
│   │   │   ├── writer.ts           # Page writer with validation pipeline
│   │   │   ├── post-write.ts       # Post-write linting
│   │   │   ├── scaffold.ts         # Page scaffolding
│   │   │   ├── slug-registry.ts    # Slug registry for dedup
│   │   │   └── validators/         # Back-link, citation, link, triple-hr validators
│   │   ├── resolvers/
│   │   │   ├── index.ts
│   │   │   ├── interface.ts        # Resolver interface
│   │   │   ├── registry.ts         # Resolver registry
│   │   │   └── builtin/            # Built-in resolvers (URL-reachable, X API)
│   │   └── enrichment/
│   │       ├── budget.ts           # Enrichment budget management
│   │       └── completeness.ts     # Completeness scoring
│   ├── commands/
│   │   ├── (all CLI commands...)   # init, sync, import, embed, doctor, jobs, agent, etc.
│   │   └── migrations/             # TS migration orchestrators by version
│   └── mcp/
│       ├── server.ts               # MCP stdio server (generated from operations)
│       └── tool-defs.ts            # buildToolDefs() — shared MCP+subagent
├── skills/                         # Fat markdown skills (tool-agnostic agent instructions)
│   ├── RESOLVER.md                 # Skill routing table
│   ├── _brain-filing-rules.md      # Cross-cutting brain filing rules
│   ├── _output-rules.md            # Output quality standards
│   ├── conventions/                # Cross-cutting rules (quality, model-routing, etc.)
│   └── (26 skill directories...)
├── test/                           # Unit tests (~120 files)
│   └── e2e/                        # E2E tests (real Postgres + pgvector)
├── eval/
│   └── data/world-v1/              # Fictional evaluation dataset (~200 JSON fixtures)
├── docs/
│   ├── guides/                     # Individual guides
│   ├── benchmarks/                 # Search quality benchmark results
│   ├── mcp/                        # Per-client MCP setup guides
│   ├── ethos/                      # Architecture philosophy essays
│   └── designs/                    # System design documents
├── scripts/                        # Build scripts, CI guards
├── recipes/                        # Integration recipe YAML files
├── templates/                      # Identity templates (SOUL.md, USER.md, etc.)
├── package.json                    # bun project, TypeScript, ESM
├── bunfig.toml                     # Bun config
└── docker-compose.test.yml         # Test Postgres with pgvector
```

## Entrypoints

1. **CLI**: `src/cli.ts` — `gbrain <command> [args]`
   - Runtime: `bun src/cli.ts` (dev) or compiled binary `bin/gbrain`
   - Dispatches to shared operations (engine-backed) or CLI-only commands
   - Sets `OperationContext.remote = false` (trusted caller)

2. **MCP Server**: `src/mcp/server.ts` — `gbrain serve`
   - Listens on stdio using `@modelcontextprotocol/sdk`
   - Sets `OperationContext.remote = true` (untrusted caller)
   - Exposes same operations as the CLI (generated from `operations.ts`)

3. **Library**: `src/core/index.ts` — consumed by downstream agent forks
   - Exports: `BrainEngine`, `operations`, `MinionQueue`, `MinionWorker`, etc.

## Key files

### Contract layer
- `src/core/operations.ts` — ~41 operations, each with `{ name, params, handler, cliHints }`
- `src/core/engine.ts` — `BrainEngine` interface (~40 methods)
- `src/core/types.ts` — `Page`, `Chunk`, `SearchResult`, `Link`, `BrainHealth`, etc.

### Engine implementations
- `src/core/pglite-engine.ts` — embedded Postgres via WASM (zero-config, local)
- `src/core/postgres-engine.ts` — remote Postgres+pgvector (Supabase/self-hosted)
- `src/core/engine-factory.ts` — dynamic import based on `config.engine`

### Search pipeline
- `src/core/search/hybrid.ts` — RRF fusion pipeline (keyword + vector → fuse → cosine re-score → backlink boost → dedup)
- `src/core/search/intent.ts` — zero-latency heuristic intent classifier
- `src/core/search/expansion.ts` — multi-query expansion via Claude Haiku
- `src/core/search/dedup.ts` — source-aware dedup, compiled truth guarantee
- `src/core/embedding.ts` — OpenAI text-embedding-3-large (1536-dim), batch+retry

### Ingest pipeline
- `src/core/import-file.ts` — `importFromContent`: parse → hash → embed → DB transaction
- `src/core/markdown.ts` — frontmatter parsing, body splitting (compiled_truth + timeline)
- `src/core/chunkers/recursive.ts` — primary chunker

### Minions (job queue)
- `src/core/minions/queue.ts` — `MinionQueue` class
- `src/core/minions/worker.ts` — `MinionWorker` class
- `src/core/minions/handlers/subagent.ts` — LLM loop (crash-resumable, Anthropic API)
- `src/core/minions/tools/brain-allowlist.ts` — 11-tool allowlist for subagents

### Config
- `~/.gbrain/config.json` — saved engine config (postgres URL or pglite path)
- `src/core/config.ts` — `loadConfig()`: env vars > config file
- Env vars: `GBRAIN_DATABASE_URL`, `DATABASE_URL`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`

### Schema
- `src/schema.sql` — DDL for: sources, pages, content_chunks, links, tags, timeline_entries, raw_data, page_versions, ingest_log, config, access_tokens, mcp_request_log, files, file_migration_ledger, minion_jobs, subagent_messages, subagent_tool_executions, gbrain_cycle_locks, rate_leases

### Skills/prompts location
- `skills/RESOLVER.md` — agent routing table (which skill to use when)
- `skills/_brain-filing-rules.md` — cross-cutting filing conventions
- `skills/*/SKILL.md` — individual skill files (fat markdown, tool-agnostic)
- `templates/` — SOUL.md, USER.md, ACCESS_POLICY.md templates

## Commands discovered

CLI commands (from `src/cli.ts`):
- **Setup**: init, upgrade, post-upgrade, check-update, doctor, migrate, apply-migrations
- **Pages**: get, put, delete, list, history, revert, versions
- **Search**: search (keyword), query/ask (hybrid), call (raw tool)
- **Import/Export**: import, sync, extract, export
- **Files**: files (list/upload/signed-url/sync/verify)
- **Embeddings**: embed
- **Links**: link, unlink, backlinks, graph, graph-query, orphans
- **Tags**: tags, tag, untag
- **Timeline**: timeline, timeline-add
- **Tools**: extract, check-backlinks, lint, report, check-resolvable, dream
- **Jobs (Minions)**: jobs submit/list/get/cancel/retry/prune/stats/work/smoke
- **Agent**: agent run, agent logs
- **Admin**: stats, health, config, integrations, sources, features, autopilot, serve, resolvers, integrity, repair-jsonb, skillpack-check

## Important classes/functions

### Core
- `BrainEngine` interface (engine.ts) — 40+ methods for all brain operations
- `OperationContext` (operations.ts) — context passed to every operation handler
- `OperationError` (operations.ts) — typed errors with codes and suggestions
- `loadConfig()` (config.ts) — env-first config loading
- `hybridSearch()` (search/hybrid.ts) — full pipeline
- `importFromContent()` (import-file.ts) — parse→chunk→embed→DB
- `runCycle()` (cycle.ts) — 6-phase maintenance cycle

### Minions
- `MinionQueue.add()` — submit job (4th arg `trusted` prevents injection)
- `MinionWorker.start()` — polling loop, concurrency-controlled
- `makeSubagentHandler()` — factory for LLM loop handler
- `buildBrainTools()` — subagent tool registry with namespace enforcement

### Security
- `validateUploadPath()` — strict vs loose modes (remote vs local)
- `validatePageSlug()` — allowlist-based slug validation
- `validateFilename()` — filename allowlist validation
- `BRAIN_TOOL_ALLOWLIST` — 11-name set for subagent tools
- `isProtectedJobName()` — guards shell/subagent job names

## Prompts/rules/skills locations
- `skills/RESOLVER.md` — routing rules for skill selection
- `skills/*/SKILL.md` — 26 individual skill files
- `skills/conventions/*.md` — cross-cutting rules (quality, brain-first, model-routing)
- `skills/_brain-filing-rules.md` — where to file what in the brain
- `skills/_output-rules.md` — output quality standards
- `skills/migrations/*.md` — per-version agent migration instructions
- `src/core/minions/handlers/subagent.ts:57` — DEFAULT_SYSTEM prompt for subagents

## Memory/state locations
- **DB**: pages, content_chunks, links, timeline_entries, tags — the knowledge graph
- **DB**: minion_jobs, subagent_messages, subagent_tool_executions — job + LLM turn state
- **DB**: config, rate_leases, gbrain_cycle_locks — system state
- **Filesystem**: `~/.gbrain/config.json` — engine config
- **Filesystem**: `~/.gbrain/audit/shell-jobs-*.jsonl` — shell job audit
- **Filesystem**: `~/.gbrain/audit/subagent-jobs-*.jsonl` — subagent heartbeat audit
- **Filesystem**: `~/.gbrain/upgrade-errors.jsonl` — upgrade failure trail
- **Filesystem**: `~/.gbrain/sync-failures.jsonl` — sync failure bookmarks
- **Filesystem**: `~/.gbrain/update-state.json` — schema adoption state

## Tool integration locations
- `src/mcp/server.ts` — MCP stdio tool dispatch
- `src/core/minions/tools/brain-allowlist.ts` — subagent tool allowlist
- `src/core/minions/handlers/subagent.ts` — tool execution loop
- `src/core/operations.ts` — all tool handlers

## Runtime assumptions
- Bun runtime (TypeScript-native, no compilation step in dev)
- PGLite: embedded, no server, WASM-based, macOS 26.3+ has WASM bug (#223)
- Postgres: requires pgvector + pg_trgm extensions
- OpenAI API key for embeddings (degraded keyword-only mode without)
- Anthropic API key for subagent/expansion features
- Minions worker: Postgres-only (PGLite has no concurrent writers)

## Uncertainties
- Exact `minion_jobs` table schema (not read yet — known from CLAUDE.md)
- Rate lease expiry logic details
- Full subagent crash-resume replay logic
- Multi-source query federation semantics (v0.18 is new)
- `gbrain_cycle_locks` TTL specifics
