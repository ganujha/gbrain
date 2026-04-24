# 00 — System Overview: GBrain

## BLUF

GBrain is a Postgres-native personal knowledge brain and MCP server that stores an individual's working knowledge as a graph of typed, chunked, embedded markdown pages, then exposes that knowledge to AI agents via hybrid RAG search (vector + keyword + RRF fusion), a typed link graph, and a structured timeline — making a human's private context queryable by any LLM that speaks the Model Context Protocol.

## Problem Being Solved

LLM agents have no persistent memory. Every conversation starts blank, and the model must re-derive context from whatever documents the user can attach at prompt-time. GBrain solves this by maintaining a structured, searchable knowledge graph that acts as the agent's long-term memory. The agent reads from it (search, get_page, graph traversal), writes to it (put_page, add_timeline_entry, add_link), and runs maintenance on it (sync, embed, extract).

The deeper problem is that prior "personal knowledge" tools (Obsidian, Notion, Roam) were designed for humans to browse, not for machines to query. GBrain starts from the machine query layer — hybrid RAG, typed graphs, intent detection — and adds the human-facing CLI and markdown authoring as output channels.

## Who the User/Operator Is

- **Primary**: A technical individual (investor, founder, researcher, executive) who maintains a private brain of notes on people, companies, deals, meetings, and concepts — and has an AI agent as a daily collaborator.
- **Secondary**: Downstream agent forks that embed GBrain as a library (`./engine`, `./minions`) and expose its operations as MCP tools in their own runtimes.
- **Operator**: The same person runs `gbrain serve` to expose the MCP server, `gbrain jobs work` to run the background job worker, and `gbrain dream` or `gbrain autopilot` for overnight maintenance.

## Major Subsystems

| Subsystem | Location | Role |
|-----------|----------|------|
| **Contract layer** | `src/core/operations.ts` | ~41 typed operations; single source of truth for CLI + MCP + subagent tools |
| **Engine abstraction** | `src/core/engine.ts`, `engine-factory.ts` | Pluggable storage backend (PGLite WASM or Postgres+pgvector) |
| **Hybrid search** | `src/core/search/` | Vector + keyword + RRF + cosine re-score + backlink boost + dedup |
| **Ingest pipeline** | `src/core/import-file.ts`, `chunkers/`, `embedding.ts` | Parse → chunk → embed → DB (idempotent via content hash) |
| **Knowledge graph** | `src/core/link-extraction.ts`, links table | Typed edge graph extracted from markdown / frontmatter / manual |
| **Minions (job queue)** | `src/core/minions/` | Postgres-native BullMQ-inspired queue with LLM loop handler |
| **MCP server** | `src/mcp/server.ts` | Stdio MCP server exposing all operations as tools |
| **CLI** | `src/cli.ts`, `src/commands/` | User-facing command dispatcher |
| **Skills** | `skills/` | Fat markdown files encoding agent workflows (tool-agnostic) |
| **Maintenance cycle** | `src/core/cycle.ts`, `src/commands/dream.ts` | 6-phase overnight brain upkeep |
| **Schema migrations** | `src/core/migrate.ts`, `src/commands/migrations/` | Versioned, idempotent SQL + handler orchestrators |

## External Dependencies / Integrations

| Dependency | Purpose | Required? |
|------------|---------|-----------|
| **OpenAI API** (`text-embedding-3-large`) | Vector embeddings for semantic search | No (degrades to keyword-only) |
| **Anthropic API** (Claude) | Subagent LLM loops, query expansion via Haiku | No (Minions subagent + expansion only) |
| **@electric-sql/pglite** | Embedded Postgres WASM (PGLite engine) | Only for PGLite engine |
| **postgres.js** | Postgres connection pooling (Postgres engine) | Only for Postgres engine |
| **pgvector** | Vector type + cosine ops in Postgres | Yes for Postgres engine |
| **pg_trgm** | Trigram fuzzy matching (title search, slug resolution) | Yes for both engines |
| **@modelcontextprotocol/sdk** | MCP stdio server protocol | For `gbrain serve` |
| **@aws-sdk/client-s3** | S3 file storage backend | Optional; local/Supabase also supported |
| **gray-matter** | YAML frontmatter parsing | Core (all markdown) |
| **marked** | Markdown rendering (publish command) | For `gbrain publish` only |
| **Groq API** (optional) | Whisper transcription (primary) | Optional; falls back to OpenAI |
| **Supabase** | Managed Postgres + storage (recommended for 1000+ pages) | Optional; PGLite for small brains |

## What Makes This Interesting from an Agentic Systems Perspective

1. **Contract-first dual-surface design**: One definition in `operations.ts` generates both the CLI help text and the MCP tool schema — no drift between human and machine interfaces.

2. **Layered trust model with explicit context passing**: `OperationContext.remote` distinguishes trusted CLI callers from untrusted MCP agents. The same code path enforces different security postures depending on who calls it.

3. **Crash-resumable LLM agent loop**: The Minions subagent handler persists every LLM turn and every tool execution to Postgres. A killed worker resumes mid-conversation without loss, by replaying persisted turns and re-running pending idempotent tools.

4. **Hybrid memory architecture**: Short-term context is the LLM conversation. Long-term memory is the brain DB. The subagent can write its own pages under a namespaced prefix (`wiki/agents/<id>/`), creating a controlled durable scratchpad without cross-contaminating the human's brain.

5. **Typed knowledge graph as signal amplifier**: Backlink counts boost search results logarithmically — pages that many other pages point to surface higher. The graph structure encodes human curation signals without requiring explicit scores.

6. **Zero-cost intent detection gates retrieval strategy**: Before any API call, a regex classifier decides whether to retrieve `compiled_truth` (entity queries) or `timeline` (temporal queries), saving token budget and latency on the majority of queries.

7. **Pluggable engine with behavioral contract**: The `BrainEngine` interface enforces identical semantics between PGLite (laptop dev, zero config) and Postgres+pgvector (production). Migration between engines is bidirectional (`gbrain migrate --to supabase`).
