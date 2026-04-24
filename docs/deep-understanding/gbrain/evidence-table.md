# Evidence Table — GBrain

| Claim | Evidence File | Confidence | Verification Step |
|-------|--------------|------------|-------------------|
| Contract-first architecture: CLI and MCP both generated from `operations.ts` | `src/cli.ts:13-18`, `src/mcp/server.ts:39`, `src/core/operations.ts:1-5` | High | Run `gbrain --tools-json` and compare output to operation names in operations.ts |
| Two pluggable engines: PGLite and Postgres | `src/core/engine-factory.ts`, `src/core/pglite-engine.ts`, `src/core/postgres-engine.ts` | High | `grep -r "kind:" src/core/pglite-engine.ts src/core/postgres-engine.ts` |
| `OperationContext.remote` is the trust boundary | `src/core/operations.ts:168-191`, `src/mcp/server.ts:62`, `src/core/minions/tools/brain-allowlist.ts:139` | High | `grep -rn "ctx.remote" src/core/` |
| Hybrid search uses RRF fusion | `src/core/search/hybrid.ts:7-9`, `src/core/search/hybrid.ts:167-209` | High | Code inspection; constants `RRF_K = 60`, `COMPILED_TRUTH_BOOST = 2.0` |
| Backlink boost applied after cosine re-score, before dedup | `src/core/search/hybrid.ts:139-149` (comments + code order) | High | Line-by-line inspection of hybridSearch() |
| Vector embeddings use OpenAI text-embedding-3-large 1536-dim | `src/core/embedding.ts:10-12`, `src/schema.sql:87` (`vector(1536)`) | High | `grep -n "text-embedding-3-large\|1536" src/core/embedding.ts src/schema.sql` |
| Query intent classifier has zero LLM cost | `src/core/search/intent.ts:1-9` (comment), pattern matching only | High | No async, no API call; `grep -n "import\|fetch\|embed" src/core/search/intent.ts` |
| Subagent loop is crash-resumable via DB persistence | `src/core/minions/handlers/subagent.ts:3-14`, `subagent_messages` table in schema.sql | High | `grep -n "subagent_messages\|subagent_tool_executions" src/schema.sql` |
| MCP server hard-codes `remote: true` | `src/mcp/server.ts:62` | High | Direct inspection of server.ts startMcpServer() |
| CLI hard-codes `remote: false` | `src/cli.ts:156-159` | High | Direct inspection of makeContext() |
| Brain tools allowlist has 11 entries | `src/core/minions/tools/brain-allowlist.ts:47-59` | High | Count entries in BRAIN_TOOL_ALLOWLIST |
| put_page has fail-closed subagent namespace guard | `src/core/operations.ts:263-271` | High | Code inspection of put_page handler |
| Rate leases use advisory locks | `src/core/minions/rate-leases.ts` (inferred from CLAUDE.md), `pg_advisory_xact_lock` in schema | Medium | `grep -rn "advisory" src/core/` |
| Schema migrations are idempotent | `src/core/migrate.ts`, all DDL uses `CREATE TABLE IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS` | High | `grep -n "IF NOT EXISTS" src/schema.sql | wc -l` |
| Progress always writes to stderr | `src/core/progress.ts`, `scripts/check-progress-to-stdout.sh` (CI guard) | High | Run `gbrain doctor 2>/dev/null` and verify stdout is clean |
| PGLite default for new installs | `src/commands/init.ts` (inferred), CLAUDE.md description | Medium | Run `gbrain init` without flags and inspect config |
| Embedding degrades gracefully without OpenAI key | `src/core/search/hybrid.ts:81-95` | High | `grep -n "OPENAI_API_KEY" src/core/search/hybrid.ts` |
| Shell handler requires GBRAIN_ALLOW_SHELL_JOBS=1 | `src/core/minions/handlers/shell.ts` (from CLAUDE.md), env gated | Medium | `grep -n "GBRAIN_ALLOW_SHELL_JOBS" src/core/minions/handlers/shell.ts` |
| Chunker uses 300-word target with 50-word overlap | `src/core/chunkers/recursive.ts` constants | Medium | `grep -n "target\|overlap" src/core/chunkers/recursive.ts` |
| Import pipeline hashes all frontmatter fields | `src/core/import-file.ts:74-83` | High | Direct inspection of hash input object |
| Skills are fat markdown files in skills/ dir | `ls skills/*/SKILL.md`, `skills/RESOLVER.md` | High | `find skills/ -name "SKILL.md" | wc -l` |
| Minion jobs are Postgres-native, no external broker | `src/core/minions/queue.ts:1-9` (BullMQ-inspired comment), DB tables only | High | No Redis/RabbitMQ dependency in package.json |
| Multi-source tenancy added in v0.18.0 | `src/schema.sql:9-43` (sources table comments), `CLAUDE.md` | High | `grep -n "v0.18" src/schema.sql` |
| tsvector trigger covers title(A) + compiled_truth(B) + timeline(C) | `src/schema.sql:313-338` | High | Direct DDL inspection |
| HNSW index used for vector search | `src/schema.sql:94` (`USING hnsw (embedding vector_cosine_ops)`) | High | Direct DDL inspection |
| `gbrain dream` is the maintenance cycle CLI | `src/commands/dream.ts`, `src/core/cycle.ts:runCycle()` | High | `gbrain dream --help` |
| Subagent spawns use fan-out + aggregator pattern | `src/commands/agent.ts` (CLAUDE.md), `src/core/minions/handlers/subagent-aggregator.ts` | High | `grep -n "aggregator\|fanout" src/commands/agent.ts` |
| Max 5MB page content | `src/core/import-file.ts:38-68` (`MAX_FILE_SIZE = 5_000_000`) | High | Direct inspection |
| JSONB double-encode was a historical bug | `src/commands/repair-jsonb.ts`, `scripts/check-jsonb-pattern.sh` | High | `cat scripts/check-jsonb-pattern.sh` |
| Access tokens table for remote MCP authentication | `src/schema.sql:226-238` | High | Direct DDL inspection |
| Minions default max_stalled = 5 | `src/schema.sql` (max_stalled DEFAULT 5 after v0.14.3 fix), CLAUDE.md | High | `grep "max_stalled" src/schema.sql` |
