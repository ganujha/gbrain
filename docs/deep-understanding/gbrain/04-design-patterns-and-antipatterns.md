# 04 — Design Patterns and Anti-Patterns: GBrain

## Strong Design Patterns

### 1. Contract-First Operation Layer

Every user-facing capability is defined once in `operations.ts` as an `Operation` object with typed params, a handler, and CLI hints. The CLI, MCP server, and subagent tool registry all derive from this single source. Schema drift between interfaces is structurally impossible — pinned by `test/mcp-tool-defs.test.ts` and `test/parity.test.ts`.

**Why it's strong**: Three surfaces (CLI, MCP, subagent) stay synchronized automatically. Adding a new operation means one edit in one file.

### 2. Explicit Trust Boundary via Context Object

`OperationContext.remote` is a simple boolean but encodes the entire trust model. Every security-sensitive operation checks `ctx.remote` at the handler level (not at the dispatch level), which means security is co-located with the business logic that needs it.

The "fail-closed by default" rule (`remote` unset defaults to strict behavior) is a second layer: a misconfigured caller that forgets to set the flag defaults to the more restrictive posture.

```typescript
// Unset = strict (defense-in-depth)
const strict = ctx.remote !== false;
```

### 3. Hash-Based Idempotent Ingest

The import pipeline computes SHA256 of the full parsed content (title + type + compiled_truth + timeline + frontmatter + sorted tags) before touching the DB. If the hash matches the stored `content_hash`, the import is a no-op. This makes `gbrain sync` safe to run on every git commit — it only does work when content actually changed.

**Trade-off**: The hash includes frontmatter, so adding a metadata field without changing content triggers a re-embed. This is the correct behavior but can surprise users who do bulk frontmatter updates.

### 4. Crash-Resumable LLM Loop

The subagent handler treats `subagent_messages` and `subagent_tool_executions` as the single source of truth. On resume after a crash, it loads prior messages, trusts persisted `complete/failed` tool executions, and only re-runs `pending` ones (marked idempotent by the allowlist).

This pattern eliminates the most common failure mode in LLM agents: the worker dies mid-turn and the entire conversation is lost. Replaying from DB is cheap.

**Trade-off**: Every turn writes to DB before the next LLM call. Adds ~5ms per turn for the extra SQL. Worth it for production reliability.

### 5. Layered Search with No-Op Fallbacks

The hybrid search pipeline degrades gracefully at every step:
- No OpenAI key → keyword-only (no error)
- Embedding failure → keyword-only (non-fatal catch)
- Expansion failure → original query only (non-fatal catch)
- Backlink boost failure → unboosted ranking (non-fatal catch)
- detail=low returns 0 → auto-escalate to detail=high

This makes the search pipeline usable without any API keys, progressively better as keys are added.

### 6. Multi-Level Idempotency for Jobs

Jobs have three idempotency mechanisms:
1. `idempotency_key` UNIQUE partial index → same-key submission returns existing job
2. `ON CONFLICT DO NOTHING` for links/chunks/timeline rows
3. Tool execution `pending → complete/failed` ledger in subagent_tool_executions

These compose: a crashed agent-run can be resubmitted with the same idempotency key and will not create a duplicate job.

### 7. Postgres-Native Job Queue (No External Broker)

BullMQ patterns (claim with SKIP LOCKED, stall detection, backoff, cascade kill) implemented entirely in Postgres SQL. No Redis/RabbitMQ dependency. The same DB that stores the brain also queues the jobs — one fewer moving part.

**Trade-off**: Polling interval (5s default). No push notifications. Long-running workers sleep between polls. Acceptable for a personal brain with low job throughput.

### 8. Logarithmic Backlink Boost

The search scoring formula:
```
score *= (1 + 0.05 * log(1 + backlink_count))
```

This is a natural "human curation signal amplifier." Pages that many other pages link to are probably important. The logarithm prevents runaway boost (100 backlinks ≈ 1.23x, not 6x). Applied after cosine re-score, before dedup, so it influences which chunks per page survive.

### 9. Advisory Locks for Reconciliation Safety

`put_page` acquires a transaction-scoped advisory lock `pg_advisory_xact_lock(hashtext(slug)::bigint)` before reconciling graph links. This prevents two concurrent `put_page` calls on the same slug from creating duplicate or conflicting link rows. The lock dies with the transaction — no leak risk.

### 10. Engine Discriminator Without Instanceof

`BrainEngine.kind: 'postgres' | 'pglite'` allows migration code and other consumers to branch on engine type without `instanceof` checks or dynamic imports. Discriminated unions over inheritance hierarchies — cleaner for TypeScript.

---

## Weak Patterns / Risks / Technical Debt

### 1. No Session-Level Rate Limiting for MCP

The MCP server accepts any tool call from any connected client. There is no per-session quota, no request throttling, and no concurrency limit for the MCP path. A runaway external agent could submit 1000 `query` calls in parallel, exhausting OpenAI embedding budget.

**Risk**: Cost amplification attack by a misbehaving or compromised agent.
**Mitigation missing**: Per-token or per-minute quota on MCP requests.

### 2. Serial Tool Dispatch in Subagent

The subagent handler dispatches tools sequentially:
```typescript
for (const toolUse of toolUseBlocks) {
  const result = await toolDef.execute(...);
}
```

The Anthropic API allows parallel `tool_use` blocks in a single response. Sequential dispatch means a subagent that needs 5 `get_page` reads incurs 5x serial latency instead of 1x parallel.

**Acknowledged**: `NOT in v0.15: parallel tool-use dispatch` (comment in subagent.ts:22).

### 3. Context Window Accumulation Without Summarization

The subagent loads all prior `subagent_messages` rows into the Anthropic messages array on every turn. After 15+ turns, this can fill the context window. There is no automatic summarization or sliding window. `max_turns=20` is a safety valve, not a real solution.

**Risk**: Long-running multi-step tasks fail silently when context overflows (Anthropic returns an error that the handler does not gracefully handle as a recovery).

### 4. PGLite WASM Bug on macOS 26.3 (#223)

The `pglite-engine.ts:connect()` wraps `PGlite.create()` in try/catch with an error message pointing at the macOS 26.3 WASM bug. The lock is released on failure. But there is no automatic retry or fallback.

**Risk**: PGLite users on affected macOS versions get a useful error message but no recovery path — they must switch to Postgres engine.

### 5. Auto-Link Regex False Positives

The auto-link post-hook in `put_page` matches bare slugs (`people/alice`, `companies/acme`) anywhere in page text, including code fences, quoted strings, and embedded examples. Disabled for `ctx.remote = true`, but active for CLI imports.

**Risk**: A page that explains how to use GBrain (e.g., "navigate to people/alice") creates a spurious graph edge to `people/alice`. This inflates backlink counts and biases search.

### 6. No Embedding Update on Content Drift

If a page's content changes between `put_page` writes but the embedding was generated with an older model (e.g., before `text-embedding-3-large`), the `model` field on `content_chunks` records the old model. There is no automatic re-embedding when the model changes.

**Risk**: Semantic search quality degrades silently as pages accumulate with mixed embedding models. `gbrain embed --all` is the manual fix but not triggered automatically.

### 7. Global Singleton CLI Options

`setCliOptions()` / `getCliOptions()` in `cli-options.ts` use module-level mutable state. In tests, this creates implicit cross-test coupling if tests call functions that read `cliOpts`.

**Risk**: Test isolation failure when tests set different cli option states. Tests must use the module's `setCliOptions` to reset state between runs.

### 8. Configuration File Secrets in Plaintext

`~/.gbrain/config.json` stores `openai_api_key` and `anthropic_api_key` in plaintext (chmod 0600, but plaintext). Any process running as the same user can read API keys.

**Risk**: API key exposure if the machine is compromised, or if the config file is accidentally included in backups/containers.

---

## Hidden Assumptions

1. **Single Postgres user**: The schema assumes one user owns all tables. No row-level security on the brain tables (by default) — any connection to the DB can read all data. `docs/guides/rls-and-you.md` documents how to add RLS for Supabase deployments.

2. **English-language content**: The tsvector trigger uses `to_tsvector('english', ...)`. Non-English content will have poor keyword search quality (wrong stemming, stop words).

3. **Flat slug namespace**: Slugs like `people/alice-example` imply a directory structure, but there is no enforced hierarchy. Circular references are possible in the link graph (handled by cycle detection in traverseGraph, but slugs can be arbitrary).

4. **PGLite is single-writer**: Any command that calls `gbrain jobs work` on PGLite will fail because PGLite has no concurrent writer support. The Minions worker explicitly requires Postgres.

5. **OpenAI text-embedding-3-large at 1536 dimensions**: The schema has `vector(1536)` hard-coded. Switching embedding models requires a full re-migration (new vector dimension, recompute all embeddings).

6. **`gbrain serve` connects one engine for server lifetime**: If the Postgres connection drops mid-session, the server errors. No automatic reconnect loop.

---

## Likely Failure Modes

| Failure | Trigger | Symptom | Detection |
|---------|---------|---------|-----------|
| Embedding budget exhaustion | Large import without rate limit guard | All new pages skip embedding | `gbrain doctor` (embed coverage < 100%) |
| Stale search index | Page updated but embedding not refreshed | Old content returned for semantic queries | `gbrain health` (stale_pages count) |
| Wedged migration | 3 consecutive partial completions | `gbrain doctor` warns on schema_version | `gbrain doctor --json` |
| Worker stall | SIGKILL during job execution | Job stays 'active' with expired lock | `gbrain jobs stats` (active with old lock) |
| PGLite WASM crash | macOS 26.3 | Error on `gbrain init` | `gbrain doctor` (with message pointing to #223) |
| Context overflow | Subagent > 20 turns | Job fails with Anthropic API error | `gbrain agent logs <id>` |
| Slug collision | Two sources with same slug | `UNIQUE (source_id, slug)` enforced, insert fails | `gbrain sync` error output |
| Advisory lock timeout | High concurrency put_page | Deadlock or long wait | Postgres pg_locks view |
| JSONB double-encode | postgres.js v3 `${JSON.stringify(x)}::jsonb` | `jsonb_typeof='string'` rows | `gbrain doctor` (jsonb_integrity check) |

---

## Reliability Risks

- **No circuit breaker on OpenAI API**: Embedding calls retry 5x with backoff. A prolonged OpenAI outage blocks all `put_page` operations (unless `noEmbed: true`).
- **Postgres connection pooling**: Default pool size 10. Under `gbrain upgrade` subprocess spawning, pool exhaustion can occur. `GBRAIN_POOL_SIZE=2` mitigates for transaction poolers.
- **No health endpoint for MCP server**: `gbrain serve` provides no built-in health check. External monitors can't distinguish "idle" from "crashed."

---

## Context-Management Risks

- No automatic context window management in subagent loop
- No summarization of prior turns before submitting to Anthropic
- Long tool outputs (e.g., full page content from `get_page`) are stored verbatim in `subagent_messages.content_blocks` and re-sent every turn
- No "forget" mechanism to prune old or irrelevant turns from the running conversation

---

## Security/Safety Risks

| Risk | Severity | Mitigated? |
|------|---------|-----------|
| Prompt injection via auto-link extraction | Medium | Yes — disabled for MCP callers (`remote=true`) |
| Path traversal in file upload | High | Yes — `validateUploadPath()` with realpath confinement |
| Slug injection (RTL override, control chars) | Medium | Yes — `validatePageSlug()` allowlist |
| Filename injection (hidden files, CLI flags) | Medium | Yes — `validateFilename()` allowlist |
| Protected job name bypass via trim evasion | High | Yes — name is trimmed before check |
| Subagent writes outside namespace | High | Yes — fail-closed check in put_page handler |
| MCP caller submitting shell jobs | High | Yes — isProtectedJobName() check + allowProtectedSubmit flag |
| Rate lease manipulation | Medium | Partial — advisory locks, but no auth on lease operations |
| API keys in plaintext config | Medium | Partial — chmod 0600 only |
| Unlimited stdin size | Low-Medium | Yes — 5MB stdin cap in cli.ts:142 |

---

## Observability Gaps

- No distributed trace IDs across tool call chains
- No metrics collection (Prometheus, Datadog) built-in
- Shell/subagent audit logs are JSONL files, not queryable
- MCP request log table (`mcp_request_log`) stores operations but no request bodies or parameters
- No alerting system for wedged migrations, exhausted leases, or high stall rates
- `gbrain doctor` output is human-readable, not machine-queryable without `--json`
- Subagent token rollup is stored per-job but not aggregated to a dashboard

---

## Cost/Latency Trade-offs

| Operation | Latency | Cost | Notes |
|-----------|---------|------|-------|
| `search` (keyword only) | ~10ms | None | GIN/tsvector scan |
| `query` (hybrid, no expansion) | ~200-400ms | 1 embedding call | OpenAI embed + vector scan + RRF |
| `query` (with expansion) | ~1-2s | 1 embed + 1 Haiku call | Haiku generates 3-5 query variants |
| `put_page` (with embed) | ~1-3s | N embedding calls (N chunks) | Chunk count depends on content size |
| `gbrain import <dir>` | minutes | N embedding calls | Parallelized up to batch size |
| Subagent turn | ~2-5s per turn | 1 LLM call + tool calls | Prompt cache reduces cost on turns 2+ |
| `gbrain dream` | minutes | embed calls for stale pages | 6-phase cycle; embed is dominant |

---

## Suggestions for Hardening

1. **Add per-session MCP quota**: Implement token-per-minute or call-per-minute limiting for MCP tool calls, keyed to the access token or session.

2. **Parallel tool dispatch in subagent**: Dispatch independent tool_use blocks in parallel. The reply reconciliation logic already handles mixed outcomes.

3. **Context window management**: Implement sliding window + automatic summarization of old turns when `subagent_messages` exceeds 80% of the model's context limit.

4. **Structured secrets management**: Store API keys in OS keychain (macOS Keychain, Linux Secret Service) instead of plaintext config.

5. **Embedding model versioning**: Add `embedding_model_version` to `content_chunks`. Trigger re-embedding when model changes, or at minimum, surface a `gbrain embed --stale-model` command.

6. **Health endpoint for serve mode**: Add a minimal HTTP health check port to `gbrain serve` for container orchestration.

7. **Auto-link fingerprinting**: Hash extracted links per-page and skip reconciliation when the page's link fingerprint is unchanged, reducing DB writes on sync.

8. **MCP reconnection loop**: Wrap the engine connection in `gbrain serve` with a retry loop to handle transient Postgres disconnects.
