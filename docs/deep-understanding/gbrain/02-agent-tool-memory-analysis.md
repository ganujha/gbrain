# 02 — Agent, Tool, and Memory Analysis: GBrain

## What Counts as the "Agent Loop"

GBrain has two agent loops operating at different levels:

### Level 1: External Agent (Your LLM Client)

The external agent (Claude Desktop, Claude Code, a downstream fork) connects to GBrain via the MCP server and uses the brain as a tool. The loop is:

```
User prompt → LLM agent → MCP tool call to GBrain → LLM processes result → next tool call
```

GBrain is a **tool server** in this loop, not the agent. The skills in `skills/` define how the external LLM agent should use GBrain tools.

### Level 2: Internal Subagent (Minions)

When the user runs `gbrain agent run <prompt>`, GBrain itself runs an internal LLM loop:

```
subagent job submitted → worker claims job → LLM call with brain tools
  → tool dispatch → persist to DB → next LLM call → repeat until stop_reason ≠ tool_use
```

This is GBrain acting as **both the agent runtime and the tool server**. The subagent can only call the 11 brain-allowed tools (read-only + namespace-scoped write).

## Single-Agent vs Multi-Agent

**Hybrid**: GBrain supports both single-agent and multi-agent patterns.

### Single subagent

```
gbrain agent run "summarize all meeting notes from Q1"
→ submits 1 subagent job
→ LLM loop queries/reads brain pages
→ writes summary to wiki/agents/<id>/q1-summary
```

### Fan-out multi-agent

```
gbrain agent run "..." --fanout-manifest manifest.json
→ submits N child subagent jobs (one per item in manifest)
→ submits 1 subagent_aggregator job as parent
→ children run in parallel (up to GBRAIN_ANTHROPIC_MAX_INFLIGHT concurrent)
→ aggregator waits for all child_done inbox messages
→ builds deterministic mixed-outcome markdown summary
```

## Coordinator/Subagent Patterns

### Pattern 1: Fan-out + Aggregator

```
agent.ts
  ├── submit N child subagent jobs (name='subagent', parent_job_id=aggregator.id)
  │   ├── child 1: LLM loop for item 1
  │   ├── child 2: LLM loop for item 2
  │   └── child N: LLM loop for item N
  └── submit 1 subagent_aggregator job (parent, on_child_fail='continue')
      → waits via child_done inbox messages
      → reads all completion outcomes
      → builds summary markdown (no LLM call in v0.15)
```

### Pattern 2: External Agent → MCP → GBrain

The most common pattern. An external LLM agent (with its own orchestration) calls GBrain tools via MCP. GBrain is a pure tool server. No internal LLM loop.

### Pattern 3: Maintenance Cycle (Autonomous)

`gbrain dream` / `gbrain autopilot` runs `runCycle()` which is a scripted (not LLM-driven) sequential pipeline. No LLM discretion — deterministic phases.

## Tool Invocation Model

### MCP tool invocation (external agent → GBrain)

```typescript
// External agent makes MCP call
{ name: "query", arguments: { question: "who is alice-example?" } }

// MCP server dispatches
const op = operations.find(o => o.name === name);
const ctx = { engine, remote: true }; // untrusted
return op.handler(ctx, params);
```

Schema is generated from `operations.ts` ParamDef → JSON Schema. The Anthropic/Claude tool schema is byte-for-byte equivalent to what MCP advertises (enforced by `test/mcp-tool-defs.test.ts`).

### Subagent tool invocation (internal LLM → brain-allowlist tools)

```typescript
// LLM returns tool_use block
{ type: "tool_use", id: "toolu_xxx", name: "brain_query", input: { question: "..." } }

// Handler dispatches
const toolDef = registry.find(t => t.name === toolUseName);
const result = await toolDef.execute(input, { engine, jobId, remote: true, signal });
```

The tool is executed synchronously (v0.15 is serial, not parallel). The result is persisted to `subagent_tool_executions` before being added to the next message array.

### Tool schema format

ParamDef → `{ type, description, required[], enum?, items? }` → Anthropic `input_schema`.
Each tool name is prefixed: `brain_query`, `brain_get_page`, etc.
`put_page` gets a namespace-scoped `slug` regex: `^wiki/agents/<subagentId>/.+`.

## Memory Model

GBrain has a **four-layer memory model**:

### Layer 1: Semantic Memory (long-term, queryable)

- **Storage**: `pages` table (compiled_truth + timeline markdown), `content_chunks` (vector embeddings)
- **Access**: `hybridSearch()` — query → embed → RRF → re-score → dedup
- **Durability**: Permanent until explicitly deleted
- **Update mechanism**: `put_page` / `gbrain import` / `gbrain sync`

### Layer 2: Relational Memory (graph structure)

- **Storage**: `links` table (typed directed edges), `timeline_entries` (date events), `tags`
- **Access**: `traverseGraph()`, `getBacklinks()`, `getTimeline()`
- **Durability**: Permanent
- **Update mechanism**: Auto-link extraction on `put_page`, `gbrain extract`

### Layer 3: Working Memory (per-job LLM conversation)

- **Storage**: `subagent_messages` table (Anthropic-native content_blocks JSONB)
- **Access**: Loaded on each LLM turn; rebuilt as messages array
- **Durability**: Persists across crashes (crash-resumable loop), deleted on `removeOnComplete`
- **Update mechanism**: Appended each turn by subagent handler

### Layer 4: Scratchpad Memory (agent-scoped writes)

- **Storage**: `pages` table under `wiki/agents/<subagentId>/` namespace
- **Access**: `put_page` (namespace-enforced), `get_page`, `search`
- **Durability**: Permanent; not deleted automatically
- **Update mechanism**: `put_page` with viaSubagent=true enforces namespace

## Session Model

### MCP session

- No formal session. Each tool call is stateless from GBrain's perspective.
- The engine connection persists for the lifetime of `gbrain serve`.
- Rate limiting is implicit (no session-level quota in v0.15).

### Subagent session

- Session = one `minion_jobs` row
- `subagent_messages` rows are the session history (persisted turns)
- Session ends when: stop_reason ≠ tool_use, max_turns reached, job cancelled/timed out
- Session can be inspected: `gbrain agent logs <job-id>`
- Session can be resumed (on crash): next claim loads prior messages + re-runs pending tools

## Context-Passing Model

### Operation context

```typescript
interface OperationContext {
  engine: BrainEngine;     // DB handle
  config: GBrainConfig;    // brain config
  logger: Logger;          // stderr logger
  dryRun: boolean;         // preview mode
  remote?: boolean;        // TRUST BOUNDARY
  viaSubagent?: boolean;   // namespace enforcement
  subagentId?: number;     // which subagent job
  jobId?: number;          // current job
  cliOpts?: CliOpts;       // --quiet / --progress-json
}
```

Context is **immutable after construction**. Not thread-shared. Passed explicitly to every operation handler — no global state injection (with one exception: `getCliOptions()` singleton from `cli-options.ts`, which is process-global).

### Subagent tool context

The subagent builds an `OperationContext` per tool call:
- `remote: true` (same as MCP — untrusted)
- `viaSubagent: true` (enforces namespace rules)
- `subagentId` from the job row
- `signal` from the job's `AbortController` (passed for cancellation)

### Between turns (LLM loop)

The LLM message history is the context window. Anthropic handles truncation. GBrain uses prompt caching (`cache_control: {type: 'ephemeral'}`) on:
- System prompt (constant across turns)
- Tools array (constant; cached after first turn)

This means the Anthropic API sees the first turn fully, but subsequent turns only pay for the new messages in the context window (system + tools are cache hits).

## Retry/Recovery Model

### Embedding retries

- 5 attempts, exponential backoff: 4s, 8s, 16s, 32s, 64s (capped at 120s)
- Rate limit 429: reads `Retry-After` header, waits accordingly
- After 5 failures: throws to caller (import marks chunk as `embedding: undefined`)

### Job retries

- Per job: `max_stalled` (default 5 for SIGKILL rescue), `max_retries` (backoff-governed)
- Backoff types: `fixed` or `exponential` with configurable jitter
- `UnrecoverableError`: immediately dead-letters without retry
- Stall detection: any job `active` with `lock_until < now()` → requeue or dead-letter

### Subagent rate lease renewal

- 3 retries (250ms, 500ms, 1000ms) for transient DB blips
- Persistent failure → throw `RateLeaseUnavailableError` (renewable: worker re-claims job later)

### Crash recovery (subagent)

```
Worker killed mid-turn
→ Job stays 'active' with expired lock_until
→ Stall handler requeues job
→ Next worker claims job
→ subagent handler loads all prior messages from DB
→ Replays pending tool executions (re-runs idempotent tools)
→ Synthesizes tool_result messages
→ Continues loop from last complete turn
```

### Migration recovery

- 3 consecutive `partial` → `wedged` state
- `gbrain apply-migrations --force-retry <version>` writes `retry` reset marker
- All orchestrators are idempotent and resumable

## Points of Determinism vs Model Discretion

### Deterministic (no model involvement)

- All ~41 operation handlers (`query`, `search`, `get_page`, etc.)
- Ingest pipeline: parse, chunk, hash, embed, write — fully scripted
- Maintenance cycle phases (lint, backlinks, sync, extract, embed, orphans)
- Schema migrations
- Intent classification (regex patterns)
- Job queue state machine (transitions are atomic SQL)
- RRF scoring formula (deterministic given inputs)

### Model discretion (LLM makes decisions)

- Which brain tools to call (subagent loop)
- What to write to `wiki/agents/<id>/` scratchpad (subagent)
- Query expansion variants (Haiku expands to 3-5 queries)
- Which operations the external agent chooses to invoke
- Natural language synthesis in aggregator (v0.16+, if added)

### Semi-deterministic (LLM path but constrained)

- `put_page` via subagent: must write under `wiki/agents/<subagentId>/` (hard constraint)
- Tool allowlist: only 11 tools available to subagent LLM (hard constraint)
- Max turns: stops after `max_turns` regardless of model intent

## What Would Break First Under Scale or Ambiguity

### Under scale

1. **Single-writer PGLite**: Cannot run `gbrain jobs work` on PGLite (Postgres only for Minions). At ~1000+ pages, recommend migrating to Supabase.

2. **OpenAI embedding rate limits**: `embedBatch` sends 100-item batches. Large imports (10K+ pages) will hit rate limits. Backoff handles transient limits, but throughput is bounded.

3. **Context window on long subagent runs**: `subagent_messages` accumulates every turn. After ~15+ turns on a complex task, the context window fills. `max_turns` (default 20) is a safety valve, but no automatic summarization compresses history.

4. **Minions worker as single-process**: `gbrain jobs work --concurrency N` runs N concurrent jobs in one process. No distributed worker support in v0.15.

5. **Search quality degrades with orphaned pages**: Backlink boost benefits well-connected pages. New pages with no inbound links are penalized. `gbrain orphans` surfaces this, but no auto-fix.

### Under ambiguity

1. **Fuzzy slug resolution returns "ambiguous"**: `get_page` with `fuzzy: true` returns `{error: 'ambiguous_slug', candidates: [...]}`. Agent must handle this error (no auto-selection).

2. **Intent classifier is purely regex-based**: Multi-intent queries (e.g., "what is X and when did they raise?") pick one intent, potentially returning the wrong detail level. Auto-escalate from detail=low to detail=high on zero results partially mitigates this.

3. **Auto-link false positives**: Bare-slug matching (`people/alice`) anywhere in page text can create unintended graph edges. Disabled for MCP callers but active for CLI imports.

4. **Subagent tool sequencing**: Tools are dispatched serially (v0.15). A subagent that needs many reads before one write has per-tool latency accumulation. No parallel tool dispatch.
