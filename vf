# Memory, State, and Checkpointing for the Brain — Design & Best Practices

**Status:** Companion to `agent-architecture.md`
**Scope:** How the orchestration runtime remembers, persists, resumes, and forgets

---

## 1. Why this needs its own doc

Tool calling gets an agent to do the right thing *once*. Memory and checkpointing determine whether it can do the right thing **reliably, across a failure, across a pause, and across many turns without degrading.** This is where most agent projects quietly fail in production: not because the model picked the wrong tool, but because a pod restart lost an in-flight session, a 200-turn conversation drowned in its own tool outputs, or a resumed approval flow silently inherited stale data.

Three concepts get conflated constantly. They are not the same thing and need different mechanisms:

| Concept | Question it answers | Lifespan | Where it lives in our stack |
|---|---|---|---|
| **State** | What is true *right now* in this turn/session? | One session | In-memory during a turn, DynamoDB between turns |
| **Checkpointing** | If this crashes or pauses, how do we resume exactly where we left off? | One session, survives process death | DynamoDB + Step Functions |
| **Memory** | What should persist and matter *beyond* this session? | Across sessions, days to indefinite | DynamoDB (structured) + OpenSearch (semantic) |

This doc covers all three, grounded in what the field has converged on — Anthropic's own published context-engineering research, LangGraph's production checkpointing patterns (the most battle-tested open framework for this specific problem), and the long-term-memory pattern popularized by Mem0/Zep — then maps each onto our AWS-native, stateless-Fargate, GSAI-backed brain.

---

## 2. The core tension, stated plainly

**More context does not mean better reasoning.** This is the single most important, most counter-intuitive finding across every source on this topic. Anthropic's own framing: context is a finite resource with diminishing marginal returns, and every model — regardless of window size — measurably degrades as the window fills with low-signal tokens. The failure mode has a name: **context rot**. It doesn't throw an error. The model just silently attends less accurately to the signal buried under the noise, and you find out from a worse answer, not a log line.

The practical consequence: memory and checkpointing design is not "store everything so nothing is lost." It's **"decide deliberately what earns a place in the context window, checkpoint durably outside of it, and compact aggressively."** Everything below serves that principle.

---

## 3. Best practices from the field, synthesized

### 3.1 Anthropic — context editing, the memory tool, and sub-agent isolation

Anthropic's own engineering research (context engineering, published and iterated through 2025–2026) establishes the reference pattern most other frameworks now converge toward. Three primitives, each solving a distinct problem:

**Context editing (compaction).** As a conversation approaches the effective window (reserving room for output), older tool calls/results are cleared or summarized, keeping the most recent and most relevant turns verbatim. Anthropic's internal evals: context editing alone delivered a measurable double-digit accuracy lift on long-horizon tasks by removing accumulated noise, and combined with the memory tool below the lift compounds further, with token consumption on long-running tasks reduced dramatically enough to make workflows viable that were previously failing outright from context exhaustion.

**The memory tool.** Rather than relying purely on what's in the context window, the agent gets an explicit tool to create/read/update/delete memory files — durable, outside the window, retrieved on demand. This is the load-bearing idea for us: **memory is a tool call, not a prompt injection.** It's auditable (you see exactly when the agent read or wrote memory), explicit (the agent decides it needs to persist something, rather than everything being persisted by default), and it survives compaction because it never lived in the window to begin with.

**Sub-agent context isolation.** For research-style or fan-out work, Anthropic's own multi-agent research system dispatches subagents with **their own isolated context windows**, each returning only a condensed 1,000–2,000 token summary to the orchestrator. Token usage was found to explain the large majority of performance variance on their benchmark — meaning *how much irrelevant context reaches the orchestrator* mattered more than almost anything else. This is the same principle as our Programmatic Tool Calling design (§5.1 of the architecture doc), applied one level up: isolate, don't accumulate.

**Just-in-time retrieval.** Rather than pre-loading full documents into context, the agent holds lightweight references (a file path, a query string, a record ID) and fetches the actual content only when a step needs it. This is precisely our `search_knowledge` tool-call pattern rather than KB pre-injection (architecture doc §5.2) — independently arrived at, now confirmed as the field's converged best practice, not just our own preference.

### 3.2 LangGraph — checkpointing as a production discipline, not a feature flag

LangGraph is the most mature open implementation of durable agent state, and its production lessons (including well-documented failure modes teams hit after shipping) are directly transferable even if we don't adopt LangGraph itself as the loop framework.

**The persistence-layer decision is the one teams get wrong first.** The recurring failure story: ship on an in-memory checkpointer, a pod restart kills every in-flight session, then the team spends a sprint retrofitting a real database under production pressure. **Lesson: pick the durable backend on day one, not after the first incident.**

**State should be small, typed, and validated — not a dumping ground.** A strict schema (Pydantic-equivalent) prevents corruption; every field costs serialization time, storage, and — critically — **context budget**, because state fields commonly get injected into prompts. The rule that generalizes: *if a field is large or rarely needed, store a reference to it, not its content.* A concrete, transferable rule from this pattern: a node that fetches a large document should store the pointer (an S3 key, a record ID) in state, never the document body. The checkpoint stays kilobytes, never megabytes, regardless of how much data the session has touched.

**Merge, don't overwrite, for append-only fields.** Without an explicit merge/reducer strategy, concurrent or partial updates to the same field silently clobber each other — last-write-wins is the default and it is usually wrong for anything like a message history or an accumulated tool-result list. **Lesson for us:** any state field that multiple steps append to (message history, tool-call ledger entries within a turn) needs an explicit append semantics in our state-update code, never a blind overwrite.

**Checkpoint selectively, not after every micro-step.** Checkpointing after a summarization/compaction step needs particular care — you must checkpoint the *post*-compaction state, or a resume replays the compaction and produces a different result than the one the user already saw. More generally: decide deliberately which steps are checkpoint boundaries; not every internal state mutation needs a durable write, but every step from which a *human-meaningful resume* might happen does.

**Time-travel / replay-with-modification.** The strongest production debugging and recovery pattern: not just "resume from crash," but the ability to rewind to an arbitrary prior checkpoint, alter the state or a tool output, and *fork* execution from there. This is what makes an incident debuggable after the fact rather than merely restartable.

**Schema versioning and migration.** State schemas evolve. Threads checkpointed months earlier must still resume correctly under a new schema version. The pattern that works: a `schema_version` field on every checkpoint, and an explicit `migrate_state()` function per version transition (inject a missing field with a sensible default, initialize a new counter to zero, etc.) run automatically when an old checkpoint is loaded. Skipping this means every schema change is a silent breaking change for any session that happens to resume across the boundary.

### 3.3 Mem0 / Zep / the long-term-memory layer pattern

Distinct from checkpointing (which is about *this session surviving*), this is the pattern for *cross-session* memory — what a returning user's agent should already "know" without re-deriving it. The converged shape across Mem0, Zep, and similar production long-term-memory systems:

- Memory is **extracted, not raw-logged** — an extraction step (often a cheap LLM call) pulls durable facts (preferences, decisions, recurring entities) out of a session, rather than storing the entire transcript as "memory."
- Extracted memories are **stored with structure** — entity, relation, timestamp, source-session — enabling both semantic retrieval (embedding search) and structured/graph queries (temporal knowledge graphs, in Zep's case), because "what did this user prefer" is often better answered by a structured lookup than a similarity search.
- Retrieval at session start is **selective, not a dump** — the system retrieves the small set of memories relevant to the *current* query, not the user's entire memory store, for exactly the context-rot reasons in §2.
- **Memory is scoped and revocable** — a production system needs the ability to forget a specific fact (a corrected preference, a deleted record, a compliance-driven deletion request), which raw transcript storage makes nearly impossible to do cleanly.

This maps directly onto multi-tenant concerns we already designed for in the cache doc (entitlement fingerprints, freshness) — long-term memory is architecturally a close cousin of the L1 semantic answer cache, with a longer lifespan and an explicit extraction step rather than a raw write-through.

---

## 4. What this means for the brain — three layers, three mechanisms

Mapping the field's converged patterns onto our stateless-Fargate, GSAI-backed, multi-tenant architecture. The brain already has no framework lock-in decided (§4 of the architecture doc left LangGraph optional, custom loop viable) — this section is framework-agnostic by design, so it holds either way.

### 4.1 Layer 1 — Turn-local working state (in-memory, ephemeral)

What a single reasoning turn needs while it's actively looping (resolve→route→retrieve→infer→gate→dispatch): the message list being built, retrieved tool set, in-flight tool-call results, loop counters.

**Rule: this layer holds references, not payloads, for anything large.** A tool that returns 2MB of rows stores an S3/DynamoDB pointer in working state and a short summary in the message; the full payload is fetched again only if a later step genuinely needs it. This is the LangGraph "external references, not content" lesson, applied without adopting LangGraph.

**Rule: state schema is strict and typed**, validated on every write (Pydantic or equivalent), for the same reason: an unvalidated field is a corruption risk and an unbounded-growth risk simultaneously.

**Rule: append-only fields have explicit merge semantics.** Message history and the tool-call ledger append; nothing overwrites them implicitly. This is enforced in the state-update layer, not left to convention.

### 4.2 Layer 2 — Session checkpointing (durable, survives crash/pause/deploy)

This is the layer that answers "if a Fargate task dies mid-loop, or an approval pause lasts three days, does the session resume correctly?" It's the direct implementation of the durable envelope already specified in the architecture doc (§4, §5.3) — this section makes it concrete.

**Storage: DynamoDB, not Fargate memory or a framework's default in-memory saver.** The lesson from §3.2 is unambiguous and directly applicable: shipping on an in-memory checkpointer is the most common first production incident in this whole space. Our Fargate tasks are already stateless by design (architecture doc §9) — checkpointing to DynamoDB is not an add-on, it's the mechanism that *makes* statelessness safe rather than just scalable.

**Checkpoint schema:**

```
DynamoDB: agent-sessions
  PK = SESSION#{session_id}
  SK = CHECKPOINT#{step_seq}          (append-only, latest = current head)

  {
    session_id, tenant_scope, manifest_version,   # PINNED at session start (§5.3, §7)
    schema_version,                                 # for migration, see below
    step_seq, step_name,                            # which loop step produced this checkpoint
    messages_ref: s3://.../session/{id}/msgs.json,  # large history → S3, not inline
    messages_tail: [...last 2-3 turns inline...],   # fast-path for resume without an S3 fetch
    tool_call_ledger: [{tool, args_hash, result_ref, status}],
    budget_remaining: {tool_calls, tokens, deadline},
    pending_approval: {tool_call_id, requested_at, task_token} | null,
    loop_state: {iteration, last_tool_hash_for_loop_detection},
    created_at, ttl
  }
```

**Checkpoint boundaries — not every micro-step.** Checkpoint after: (a) each model inference call, (b) each tool dispatch, (c) any compaction/summarization event, (d) immediately before an approval pause. Do **not** checkpoint mid-computation inside a single node's logic — that's Layer 1's job, and over-checkpointing costs write throughput for no recovery benefit, since a mid-node crash just re-runs that node from its last real checkpoint.

**Resume semantics:** on resume (post-crash or post-approval), load the latest checkpoint by `step_seq`, and if a compaction event was the most recent checkpoint, resume **from the post-compaction state**, never replay the compaction itself — replaying it risks a different summary than the one already surfaced to the user or recorded in the audit ledger, which is a correctness and auditability problem, not just a wasted call.

**Approval pauses are a checkpoint + a Step Functions task token, together.** The checkpoint captures full loop state; the task token (architecture doc §5.4, §14) is what actually suspends the workflow durably at zero compute cost. When the approval resolves, Step Functions resumes the Fargate task (or dispatches a fresh one — irrelevant, since the checkpoint is what matters, not which process reads it) from that exact checkpoint. **The manifest version pinned at session start travels with the checkpoint** — a three-day-old approval must not resume against a manifest that changed in the interim (already specified in architecture doc §10, restated here because it's the checkpoint layer that actually enforces it).

**Idempotent resume.** A resumed session must not re-execute a tool call that already completed. The `tool_call_ledger` in the checkpoint is the source of truth for "already done" — resume logic checks the ledger before re-issuing any call, on top of (not instead of) the idempotency-key mechanism at the policy gate (architecture doc §5.4), which protects against client-side retries specifically.

**Schema versioning is not optional.** `schema_version` on every checkpoint, plus a `migrate_state(checkpoint)` function per version bump — inject a missing field with a safe default, initialize a new counter to zero — run automatically on load. Sessions checkpointed before a schema change (which, given approval pauses can last days, absolutely will happen) must resume cleanly. Skipping this turns every schema change into a silent breaking change for whatever sessions happen to be paused across the deploy.

**Loop-detection state travels in the checkpoint too**, not just in memory — a repeating-tool-call loop (architecture doc §10) that happens to straddle a crash/resume boundary must still be caught; the hash history can't reset to empty just because the process restarted.

### 4.3 Layer 3 — Cross-session long-term memory (durable, tenant-scoped, explicit)

This is new relative to the architecture doc — the doc covered caching and per-session state but not "what should the agent remember about this user/tenant across entirely separate sessions." Per §3.1 and §3.3, this is deliberately **not** a raw transcript store.

**Exposed as a tool, not injected automatically.** Following Anthropic's memory-tool pattern directly: the agent has `remember(fact, scope)` and `recall(query, scope)` as tool calls, gated through the same manifest/policy machinery as every other tool (tier, reversibility — writing memory is `reversible`, reading is `read`). This keeps memory **auditable** (every write is a logged tool call with a rationale, same as any other action) and **optional per tenant** — a manifest can simply not grant these tools if a domain doesn't want persistent memory at all (a defensible default for anything compliance-sensitive).

**Extraction, not accumulation.** At session end (or periodically for long sessions), a cheap-tier model call extracts durable facts from the session — not the transcript itself. Store structured records:

```
DynamoDB: agent-memory
  PK = TENANT#{app_id}#USER#{user_id}
  SK = MEM#{memory_id}
  { fact, entity, relation, scope (user|tenant), source_session_id,
    confidence, created_at, superseded_by (for corrections), ttl (optional) }

OpenSearch: same collection as tool/KB index (architecture doc §9B), doc_type=memory
  embedding for semantic recall, tenant_scope filter — same invariant as every
  other retrieval in this system: the query-builder function is the only path in.
```

**Retrieval is selective, at turn-start, not a dump.** When a session begins (or when `recall()` is called), retrieve only the top-k memories relevant to the *current* query via the same hybrid vector+BM25 pattern already built for tool retrieval (architecture doc §5.2) — reusing infrastructure, not building a parallel system. This directly avoids the context-rot failure mode from §2: injecting a user's entire memory history at every session start is exactly the "more context, worse reasoning" trap.

**Corrections and forgetting are first-class, not an afterthought.** A new memory that contradicts an old one sets `superseded_by` rather than silently coexisting with it (which produces a confused agent citing stale preferences). A deletion request (compliance, user-initiated) is a hard delete of the record plus its embedding — the structured-extraction approach makes this actually possible, which is precisely why raw-transcript "memory" is the wrong design for a regulated environment: you cannot cleanly delete "the user's preference for X" out of a stored conversation transcript without also destroying unrelated content in the same transcript.

**This is a Phase 3+ feature, matching the architecture doc's phasing (§17: "long-term memory... adds a stale-fact correctness surface before basics are stable").** Nothing above changes that call — if anything, the extraction/correction/deletion machinery makes the case for deferring it *stronger*, since it's real engineering, not a toggle.

---

## 5. Compaction — the mechanism that keeps long sessions viable

Directly implementing §3.1's context-editing pattern for our loop (architecture doc §5.3, §13).

**Trigger:** approaching the effective window for the active model (total window minus a reserved output budget), tracked per-model from the capability matrix (architecture doc §5.1) — not a fixed token count, since the five models behind GSAI have different windows.

**What happens on trigger:**
1. Identify the oldest N turns eligible for compaction — never the most recent 2-3 turns (keep those verbatim; the model needs recent detail most).
2. Summarize the eligible span with a cheap-tier model call, **preserving tool_call/tool_result pairing** as a hard constraint (architecture doc §13) — an orphaned tool_result breaks several providers' message validation outright.
3. Replace the span with the summary in the working message list.
4. **Checkpoint the post-compaction state immediately** (§4.2) — this is the specific case called out in §3.2 as the one teams get wrong: a resume must never replay compaction and risk a different summary than what's already in the audit trail.
5. Log the compaction event to the tool-call ledger / telemetry (architecture doc §16) — compaction is a state-changing operation on the record a user or auditor might later inspect, and it should be visible, not silent.

**What must never be compacted away:** the system prompt, the pinned manifest/persona, the current turn, and any `pending_approval` context — an approval decision must be made against the actual triggering call, not a summary of it.

**Interaction with the L1 semantic answer cache (efficiency doc §9A.2):** a cache write happens *before* compaction claims the turn, using the full uncompacted answer and its real provenance/freshness tokens — never cache a compacted summary as if it were the original grounded answer.

---

## 6. Multi-tenant and security invariants specific to this layer

Restating and sharpening the invariants from the architecture and efficiency docs, because state/memory is where they're easiest to violate under implementation pressure:

- **Every checkpoint and memory record carries `tenant_scope`.** The same unit-tested query-builder that gates retrieval (architecture doc §5.2) gates checkpoint and memory reads — no second code path that queries DynamoDB or OpenSearch directly.
- **Memory writes are policy-gated like any other write** (§4.3) — `remember()` is a `reversible` tool call through Cedar, not a bypass.
- **Checkpoints are encrypted at rest (KMS)** and carry the same audit weight as the tool-call ledger — a checkpoint dump is effectively a session's full state, including any tool outputs that touched sensitive data.
- **PII/compliance deletion must reach all three layers**, not just the session transcript: Layer 2 checkpoints for that session (or a defined retention TTL that satisfies policy), Layer 3 structured memory records, and their OpenSearch embeddings. A deletion request that clears the memory table but leaves the embedding index is not actually a deletion.
- **Cross-domain sessions checkpoint provenance too** — if a session touched a granted cross-domain tool (architecture doc §11), that provenance persists in the checkpoint and in any extracted long-term memory, so a later audit can still answer "did this memory originate from a cross-domain read."

---

## 7. Failure-mode checklist (extends architecture doc §10)

| Failure | Handling |
|---|---|
| Fargate task dies mid-loop | Resume from latest DynamoDB checkpoint on a fresh task; loop-detection state intact |
| Approval pause spans a deploy | Step Functions + checkpoint outlive the deploy; pinned manifest version travels with checkpoint |
| Compaction then immediate crash | Checkpoint written *at* compaction (§5 step 4); resume sees post-compaction state, never replays |
| Schema change while sessions are paused | `schema_version` + `migrate_state()` on load (§4.2) |
| Concurrent partial updates to message history | Explicit append semantics; no implicit overwrite (§4.1) |
| Long session drowning in tool output | Compaction trigger per model window (§5); references-not-payloads in working state (§4.1) |
| Resumed session re-executes a completed tool call | Ledger-checked resume + idempotency key, two independent guards (§4.2) |
| Stale long-term memory contradicts current fact | `superseded_by` chain, not silent coexistence (§4.3) |
| Deletion request | Must clear checkpoint retention, memory record, and its embedding — all three (§6) |
| Memory retrieval floods context at session start | Selective top-k recall via existing hybrid search, not a full dump (§4.3, §2) |

---

## 8. What NOT to build yet

Consistent with the phased approach in the architecture doc:

- **No long-term memory in Phase 1–2.** Session checkpointing (Layer 2) is the actual production-blocking requirement; long-term memory (Layer 3) is a quality-of-life feature with real correctness surface (§4.3) and should wait until checkpointing is proven under load.
- **No time-travel / replay-with-modification tooling in v1** — valuable for debugging (§3.2) but it's an operational nicety once the checkpoint schema is stable, not a launch requirement. The checkpoint design above supports adding it later without a schema rewrite, which is the point of getting the schema right now.
- **No cross-tenant or cross-user shared memory**, ever, without a much more explicit design than anything in this doc — long-term memory as specified is strictly per-(tenant, user).

---

*This doc assumes the architecture and caching designs already agreed in `agent-architecture.md`. The checkpoint schema in §4.2 and the memory schema in §4.3 are the two artifacts to review most carefully before implementation — like the manifest schema, they are load-bearing and expensive to change once sessions exist against them.*
