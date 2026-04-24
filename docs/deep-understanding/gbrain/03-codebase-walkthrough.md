# 03 — Codebase Walkthrough: GBrain

## Top 20 Most Important Files

| Priority | File | Why It Matters |
|----------|------|----------------|
| 1 | `src/core/operations.ts` | CONTRACT: All 41 operations defined here. CLI + MCP + subagent tools all derive from this. Read this to understand every capability. |
| 2 | `src/core/engine.ts` | INTERFACE: The BrainEngine contract (40+ methods). Defines what every engine must implement. Read this to understand the storage abstraction. |
| 3 | `src/core/types.ts` | TYPES: All domain types (Page, Chunk, SearchResult, Link, BrainHealth). Mental model for the data shapes. |
| 4 | `src/schema.sql` | SCHEMA: All 18 database tables, DDL, indices, constraints, triggers. Source of truth for persistence. Read to understand data model. |
| 5 | `src/cli.ts` | ENTRYPOINT: CLI dispatcher. Shows the command surface, dispatch pattern, and trust boundary (`remote: false`). |
| 6 | `src/core/search/hybrid.ts` | SEARCH: Full hybrid search pipeline. RRF fusion, normalization, compiled-truth boost, cosine re-score, backlink boost, dedup. Core query-time logic. |
| 7 | `src/core/minions/handlers/subagent.ts` | AGENT LOOP: The crash-resumable LLM loop. Shows turn persistence, tool dispatch, rate lease, crash recovery pattern. |
| 8 | `src/mcp/server.ts` | MCP: How operations become MCP tools. Trust boundary (`remote: true`). ~85 lines but crucial pattern. |
| 9 | `src/core/import-file.ts` | INGEST: Full write pipeline from content string to DB. Hash dedup, chunking, embedding, transactional write. |
| 10 | `src/core/minions/queue.ts` | QUEUE: MinionQueue class. Job submission, idempotency, parent locking, cascade cancellation, inbox messaging. |
| 11 | `src/core/minions/worker.ts` | WORKER: MinionWorker. Claim, lock renewal, quiet hours, shutdown, stall handling. Production job runtime. |
| 12 | `src/core/embedding.ts` | EMBEDDING: OpenAI client, batch processing, exponential backoff, rate-limit handling. |
| 13 | `src/core/minions/tools/brain-allowlist.ts` | SECURITY: 11-tool allowlist for subagents. Namespace enforcement pattern for put_page. |
| 14 | `src/core/config.ts` | CONFIG: How config is loaded (env > file). Engine inference. Lazy config dir. |
| 15 | `src/core/cycle.ts` | MAINTENANCE: 6-phase cycle, cycle lock coordination, phase results, yield hook for job renewal. |
| 16 | `src/core/search/intent.ts` | INTENT: Zero-cost query classifier. Pattern sets and detail level mapping. Simple but high-leverage. |
| 17 | `src/core/markdown.ts` | PARSE: Frontmatter parsing, body splitting (compiled_truth vs timeline). Page type inference from slug path. |
| 18 | `src/core/minions/rate-leases.ts` | CONCURRENCY: Advisory lock pattern for rate limiting. Crash-safe lease management. |
| 19 | `src/core/progress.ts` | OBSERVABILITY: Unified stderr progress reporter. JSONL event schema, SIGINT coordination, EPIPE defense. |
| 20 | `src/core/engine-factory.ts` | FACTORY: Dynamic import pattern for tree-shaking PGLite vs Postgres. |

## Reading Order Guidance

### 30 Minutes: Understand the shape

1. **`src/core/types.ts`** (5 min) — Learn the domain model: Page, Chunk, SearchResult, Link, BrainHealth. This is the vocabulary for everything else.

2. **`src/core/engine.ts`** (5 min) — Scan the BrainEngine interface. Note: `connect`, `disconnect`, `getPage`, `putPage`, `searchKeyword`, `searchVector`, `addLink`, `traverseGraph`. This is the storage contract.

3. **`src/schema.sql`** (10 min) — Read the first 300 lines (sources, pages, content_chunks, links). Understand the data model. Note the HNSW index on embeddings, tsvector trigger, and UNIQUE NULLS NOT DISTINCT on links.

4. **`src/cli.ts:1-100`** (5 min) — See how CLI dispatches. The `cliOps` Map (from `operations.ts`) vs `CLI_ONLY` set. The `makeContext()` function and `remote: false`.

5. **`src/mcp/server.ts`** (5 min) — Compare to CLI. Same ops, different context (`remote: true`). See how trust boundary is enforced by a single boolean.

### 2 Hours: Understand the core systems

Add these after the 30-minute block:

6. **`src/core/operations.ts:1-300`** — Read the contract types (`OperationContext`, `Operation`, `OperationError`, validators). Then read 2-3 handlers: `get_page` (simple read), `put_page` (complex write with security), `query` (search orchestration).

7. **`src/core/search/hybrid.ts`** — Read completely. Trace the pipeline: keyword → vector → rrfFusion → normalize → boost → cosineReScore → backlink boost → dedup. Constants RRF_K=60, COMPILED_TRUTH_BOOST=2.0, BACKLINK_BOOST_COEF=0.05.

8. **`src/core/import-file.ts`** — Read completely. This is the core write path. Note: size guard → parse → hash → chunk → embed → transaction.

9. **`src/core/chunkers/recursive.ts`** — Skim to understand the chunking algorithm. 5-level delimiter hierarchy, 300-word target, 50-word overlap.

10. **`src/core/minions/queue.ts:1-120`** — Read the `MinionQueue.add()` method. Understand idempotency (fast path), parent locking (SELECT FOR UPDATE), child status ('waiting' or 'delayed').

11. **`src/core/minions/handlers/subagent.ts:1-200`** — Read the type definitions and the beginning of `makeSubagentHandler()`. Understand the crash-resumable architecture: `PersistedMessage`, `PersistedToolExec`, replay reconciliation.

### 1 Day: Deep understanding

Add these after the 2-hour block:

12. **`src/core/minions/worker.ts`** — Full reading. Worker lifecycle: `start()`, claim loop, in-flight tracking, stall detection, graceful shutdown (30s drain).

13. **`src/core/minions/tools/brain-allowlist.ts`** — Full reading. How ops become tools. The `namespacedPutPageSchema()` for namespace enforcement. `filterAllowedTools()` for plugin tools.

14. **`src/core/minions/rate-leases.ts`** — Read completely. The advisory lock pattern. `acquireLease()` with pre-prune, `renewLeaseWithBackoff()`, `releaseLease()`.

15. **`src/core/cycle.ts`** — Read `runCycle()`. How 6 phases compose. Cycle lock coordination (DB TTL vs file lock). `yieldBetweenPhases` hook.

16. **`src/core/migrate.ts`** — Skim MIGRATIONS array. Read `runMigration()` to understand idempotency (`IF NOT EXISTS` pattern) and handler vs SQL migrations.

17. **`src/commands/migrations/v0_11_0.ts`** — Read one orchestrator to understand the migration phase model (8 phases, idempotent, resumable, `OrchestratorResult` shape).

18. **`src/core/search/expansion.ts`** — Read `expandQuery()`. How query sanitization defends against prompt injection. How expansion integrates with hybrid search.

19. **`src/core/search/dedup.ts`** — Read completely. Source-aware dedup key `(source_id, slug)`. Max-per-page (3), cosine threshold (0.92), compiled-truth guarantee.

20. **`src/core/progress.ts`** — Read the `ProgressReporter` class. SIGINT coordination, EPIPE defense, child() compositor, `startHeartbeat()` for long single queries.

21. **`test/` directory** — Sample tests to understand behavior:
    - `test/search.test.ts` — RRF scoring assertions
    - `test/minions.test.ts` — Job queue state machine
    - `test/pglite-engine.test.ts` — Engine behavior contract
    - `test/file-upload-security.test.ts` — Security model assertions

22. **`skills/RESOLVER.md`** + 2-3 skill files — Understand how the human-facing agent workflow is encoded. Compare to the mechanical operations layer. This is the "fat skills" philosophy.

## A Path for Understanding in 30 Minutes

```
types.ts → engine.ts (interface scan) → schema.sql (first 300 lines)
→ cli.ts:1-100 → mcp/server.ts → done.
```

You now know: what data exists, what you can do with it, how CLI and MCP call the same code with different trust, and what the storage backend looks like.

## A Path for Understanding in 2 Hours

Add to the 30-minute path:
```
→ operations.ts (contract types + put_page + query handlers)
→ search/hybrid.ts (full)
→ import-file.ts (full)
→ minions/queue.ts:1-120 (add() method)
→ minions/handlers/subagent.ts:1-200 (architecture comments + types)
```

You now understand: the full write pipeline, the search pipeline, the job queue submission model, and the LLM loop architecture.

## A Path for Understanding in 1 Day

Complete everything above, plus:
```
→ minions/worker.ts (full)
→ minions/tools/brain-allowlist.ts (full)
→ minions/rate-leases.ts (full)
→ cycle.ts (full)
→ migrate.ts + v0_11_0.ts
→ search/expansion.ts + dedup.ts
→ progress.ts
→ test/minions.test.ts + test/search.test.ts
→ skills/RESOLVER.md + skills/brain-ops/SKILL.md
```

You now understand: all the systems, their failure modes, the security model, the maintenance cycle, the skills philosophy, and can run the test suite meaningfully.
