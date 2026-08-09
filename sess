# Session Management — Design & Best Practices

**Status:** Companion to `agent-architecture.md` and `agent-memory-checkpointing.md`
**Scope:** The lifecycle of a session — creation, identity, concurrency, continuity, routing, expiry — as distinct from what's *inside* a session (that's the memory/checkpointing doc) or what the loop *does* (that's the architecture doc)

---

## 1. Why this is a separate concern from state and checkpointing

The previous doc answered "if this session crashes or pauses, how does it resume correctly." This doc answers a layer above that: **what even *is* a session, who owns its identity, how many can a user or app have at once, how does a request find its way back to the right one, and when does it end.** Get this wrong and the checkpointing design underneath it doesn't matter — you'll be checkpointing the wrong thing, or two requests will collide into one session, or a session will never die and quietly cost money forever.

A session is the unit of **conversational continuity and authorization scope**. Everything else — checkpoints, working state, budget counters — hangs off a session identity. This doc defines that identity and its lifecycle precisely.

---

## 2. Core definitions — don't let these blur

Four terms get used interchangeably in most agent systems and shouldn't be here, because our multi-tenant, multi-app design needs each one distinct and independently addressable.

| Term | Definition | Identifier |
|---|---|---|
| **Session** | One continuous authorization + conversational context, from open to close | `session_id` (ULID) |
| **Turn** | One user input → one final agent output (may involve many internal loop iterations, §5.3 of the architecture doc) | `turn_id`, sequenced within a session |
| **Thread** | The persisted conversational history a user sees as "one conversation" in an app's UI — may span multiple sessions if a session expires and a new one picks up the same thread | `thread_id` |
| **Run** | One execution of the orchestration loop for one turn — the thing that gets checkpointed (memory doc §4.2) | `run_id`, 1:1 with a turn under normal operation, but a retried turn gets a new `run_id` against the same `turn_id` |

**Why the thread/session split matters:** a session has a bounded lifetime (§4) and a fixed authorization scope pinned at creation (architecture doc §7, §10). A thread is what the *user* thinks of as "my conversation with the FX bot" — that can and should outlive any single session. If a user returns after their session expired, the app opens a **new session** but rehydrates the **same thread's** visible history, so the user experience is continuous even though the underlying authorization/checkpoint boundary is not. Collapsing session and thread into one concept is the single most common design mistake here — it either forces sessions to live forever (a security and cost problem) or forces users to lose conversation history every time a session times out (a product problem). Keeping them distinct solves both.

---

## 3. Session identity and creation

### 3.1 What a session is keyed by

```
session_id (ULID — sortable by creation time, unlike UUID4)
  ├── tenant identity:   app_id (which onboarded application)
  ├── user identity:     user_id (from the verified JWT, architecture doc §6)
  ├── thread_id:         which persisted conversation this session serves
  ├── manifest_version:  PINNED at creation (architecture doc §7, §10)
  ├── channel:            web | mobile | api | batch  (§7 below)
  └── created_at, expires_at
```

**ULID over UUID4 deliberately** — sortable by time without a separate index, which matters for the expiry sweep (§4.3) and for debugging ("show me all sessions created in the last hour for this tenant") without a GSI.

**Creation is synchronous and cheap.** A session record is written to DynamoDB at first contact (architecture doc's registry, same table family as checkpoints) before any model call — this is a plain write, not something that waits on GSAI. The manifest version is resolved and pinned at this moment, not re-resolved per turn (already specified in the architecture doc; restated because session creation is where it's actually enforced).

### 3.2 Who can create a session

Session creation requires both identities verified (architecture doc §6): the app credential and the user JWT. **A session is never created from user identity alone** — an onboarded app cannot be inferred, it must be asserted and verified, because `tenant_scope` (architecture doc §5.2, §7) is meaningless without it. This is the same two-identities-travel-together principle from the architecture doc's auth section, applied at the earliest possible point.

### 3.3 Idle vs active, and what "creation" actually triggers

Creating a session record does **not** mean provisioning a dedicated resource. The brain's Fargate tasks are stateless and shared across all sessions (architecture doc §9) — a session is a row in DynamoDB plus, while a turn is actively running, an in-flight `run_id` on some task. There is no such thing as "session N is pinned to task M" outside the duration of one turn's execution. This is what makes horizontal scaling possible at all: 10,000 concurrent sessions do not require 10,000 held resources, only as many concurrent *runs* as there are turns actually executing right now.

---

## 4. Session lifecycle

### 4.1 States

```
CREATED → ACTIVE → (IDLE ⇄ ACTIVE)* → {EXPIRED | CLOSED | ARCHIVED}
                        ↓
                  PAUSED_APPROVAL  (architecture doc §5.4; own sub-state, see §6 below)
```

| State | Meaning | Trigger out |
|---|---|---|
| `CREATED` | Record written, no turn yet run | First turn starts → `ACTIVE` |
| `ACTIVE` | A turn is currently executing | Turn completes → `IDLE` |
| `IDLE` | No turn running, session still valid | New turn → `ACTIVE`; idle timeout → `EXPIRED`; user/app closes → `CLOSED` |
| `PAUSED_APPROVAL` | Mid-turn, waiting on a human decision (memory doc §4.2, architecture doc §5.4) | Approval resolves → resumes `ACTIVE`; approval timeout → policy-defined (§6) |
| `EXPIRED` | Idle timeout or absolute lifetime reached | Sweep job moves to `ARCHIVED` |
| `CLOSED` | Explicit close by user or app | Sweep job moves to `ARCHIVED` |
| `ARCHIVED` | Terminal; checkpoint/ledger retained per retention policy, session no longer resumable | — |

### 4.2 Timeouts — three independent clocks, not one

A single "session timeout" is not sufficient for this system, because idle-vs-active and interactive-vs-batch tenants (architecture doc §8.4) need genuinely different clocks:

| Clock | Typical value | Rationale |
|---|---|---|
| **Idle timeout** | 15–30 min (interactive), configurable per manifest | Resets on every turn. Protects against forgotten-open browser tabs holding scope indefinitely. |
| **Absolute session lifetime** | 8–24h (interactive), longer for batch | Hard ceiling regardless of activity — bounds how long a manifest-version pin or a JWT's implied entitlements can remain in effect without re-verification. |
| **Approval-pause lifetime** | Manifest-configurable, days if needed | Independent of the other two — an `PAUSED_APPROVAL` session is explicitly exempt from idle timeout (it's *supposed* to be idle) but should still have its own ceiling, past which the pending action is auto-declined and the requester notified, rather than sitting forever. |

**Why absolute lifetime matters even for active sessions:** a user JWT has its own expiry; a session that outlives its originating JWT's validity is running on stale authorization. The absolute lifetime should never exceed the JWT's expiry, and in practice the session layer should **re-verify the JWT on the first turn after some threshold**, not just at creation — trusting a token's validity for 24 hours because it was valid once at hour zero is a real gap in a firm environment where entitlements change.

### 4.3 Expiry — a sweep, not a per-request check alone

Two mechanisms, not one, because relying only on lazy per-request expiry checks leaves expired sessions sitting in DynamoDB indefinitely, costing storage and complicating "how many active sessions right now" queries:

- **Lazy check** (fast path): every request against a session validates `expires_at` before doing any work — this is the correctness guarantee, and it must never be skipped for latency reasons.
- **Active sweep** (housekeeping): a scheduled job (EventBridge → Lambda, or a Step Functions cadence) scans for `IDLE` sessions past their idle timeout and `ACTIVE`/`IDLE` sessions past absolute lifetime, transitions them to `EXPIRED` → `ARCHIVED`, and — this is the part easy to forget — **releases anything held on their behalf**: rate-limit reservations (architecture doc §8.3), any Redis locks, any orphaned Step Functions executions that should have completed but didn't get a clean signal.

**Orphaned `PAUSED_APPROVAL` sessions get their own sweep pass**, separate from the general one, since their timeout policy is different (§4.2) and an orphaned approval wait is a Step Functions execution actively costing nothing to hold but actively representing a decision someone is still owed a notification about — the sweep should re-notify or auto-decline per manifest policy, not just silently expire.

---

## 5. Concurrency — the part most designs get wrong

### 5.1 Multiple turns in the same session

**Default: reject, don't queue, a second turn against an `ACTIVE` session.** If a user (or a buggy client) sends a second message while the first is still processing, the correct behavior is almost always to tell the client "a turn is already in progress" (fast, clear) rather than silently queuing it behind the first — queuing produces a confusing UX where a user's second, possibly corrective message ("actually, cancel that") gets processed *after* the very thing they were trying to stop.

Enforce this with a **conditional write** on the session record: transitioning `IDLE → ACTIVE` requires the current state to actually be `IDLE`; a concurrent second request's conditional write fails, and it gets a clean "turn in progress" response rather than racing. This is a DynamoDB conditional-update, not an application-level lock — cheaper, and correct even with multiple Fargate tasks touching the same session concurrently.

**Exception — explicit cancellation.** A client should be able to send a distinct "cancel current turn" signal (not a new turn) that *is* processed immediately: it sets a cancellation flag the in-flight run checks between loop iterations (architecture doc §5.3 step 8/10), and the run terminates gracefully at the next checkpoint boundary rather than mid-tool-call. This is different infrastructure from a second turn — a signal, not a competing turn.

### 5.2 Multiple sessions for the same user

A user can legitimately have several sessions at once — a web tab and a mobile app, or two browser tabs on two different threads. This is fine and expected; sessions are independent by design (§3.1, keyed by `session_id` not just `user_id`). What needs explicit handling:

- **Per-user concurrent-session cap**, manifest-configurable, to bound worst-case resource and rate-limit consumption from one identity (a reasonable default: 5–10 concurrent sessions per user per app). Enforced at creation (§3.1) via a count query or a Redis counter, not after the fact.
- **Rate limits are per-tenant (`app_id`), not per-session** (architecture doc §8) — this is worth restating here because it's tempting to think "surely if a user has 10 sessions open they should get 10x the quota," and that's exactly backwards from a fairness and abuse-prevention standpoint. The token bucket is shared across all of one tenant's sessions.
- **Cross-session state is not shared implicitly.** Two sessions for the same user do not see each other's working state or checkpoints — the only thing that can legitimately cross a session boundary is long-term memory (memory doc §4.3), and that's explicit, extracted, and tool-gated, never an automatic bleed between concurrently open sessions.

### 5.3 Concurrency inside a turn (fan-out)

Parallel tool dispatch within one turn (efficiency doc §9A.3, architecture doc §5.3) is a *run-level* concurrency concern, not a session-level one — multiple tool calls in flight simultaneously all belong to the same `run_id`, write to the same working state (memory doc §4.1) with the append-only merge semantics already specified there, and are gated by the same turn budget (architecture doc §5.3 step 10). No new mechanism needed here; flagged only so it's not confused with §5.1's turn-level concurrency, which is a different question (can two *turns* run at once — no) from this one (can two *tool calls within one turn* run at once — yes).

---

## 6. Routing a request to the right session

### 6.1 The stateless-fleet problem

Because Fargate tasks are stateless and shared (§3.3), a request carrying a `session_id` must be able to land on *any* task and still find the session's current state. This works cleanly as long as the invariant from the memory doc holds: **all state that matters is in DynamoDB, not in a task's memory.** There is deliberately no session affinity / sticky routing at the ALB — that would reintroduce exactly the coupling the stateless design exists to avoid, and it would make Fargate autoscaling fight the load balancer instead of complementing it.

The only place anything resembling affinity exists is **within one turn's execution** — the single Fargate task running a `run_id` owns that run until it completes, checkpoints, or crashes (in which case the next resume, on any task, picks up from the last checkpoint per the memory doc). That's affinity at the run level, not the session level, and it's incidental (one HTTP request, one task, normal load-balancing) rather than a designed routing rule.

### 6.2 Streaming and long-lived connections

A turn that streams tokens back (architecture doc §9A.3) holds an open connection for the duration of that turn, which does look like session affinity from the outside but isn't one architecturally — it's a single request's connection lifetime, same as any streaming HTTP response. If that connection drops mid-turn (client network blip, not a server crash), the **run continues server-side** up to its next checkpoint or completion; the client reconnects with the `session_id` and `turn_id` and can be handed the result from the checkpoint/ledger rather than the turn being lost or duplicated. This is the same idempotent-resume mechanism from the memory doc (§4.2), triggered by a client-side disconnect rather than a server crash — one mechanism, two triggers.

### 6.3 Multi-channel continuity

A thread (§2) can be accessed from more than one channel over its life — a user starts on mobile, continues on web. Since sessions are per-channel (`channel` field, §3.1) but threads are channel-agnostic, opening a new session on a new channel against an existing `thread_id` should rehydrate the visible history from the thread's persisted record, **not** from the prior session's checkpoint (which is channel-session-specific and may be `ARCHIVED`). This is a deliberate boundary: the thread's history is a read-optimized, user-facing projection; the session checkpoint is an execution-optimized, internal-recovery structure. Conflating them means either the recovery structure has to serve reads it wasn't designed for, or the read projection has to carry recovery-grade fidelity it doesn't need — keep them as two artifacts, written at different points (checkpoint every step; thread history appended once per completed turn).

---

## 7. Channels and session variants

Not every session behaves the same way, and the manifest-driven variation principle from the architecture doc (§7) extends here:

| Channel | Session characteristics |
|---|---|
| **Interactive (web/mobile)** | Short idle timeout, `backpressure: reject` (architecture doc §8.4), streaming, single-turn-at-a-time (§5.1) |
| **API (server-to-server, an onboarded app calling on behalf of many of its own end-users)** | Session may represent a single API caller's short-lived request rather than a human's multi-turn conversation — often effectively one turn, one session, closed immediately after. Still gets a `session_id` for ledger/audit consistency, even if its lifecycle is nearly instantaneous. |
| **Batch/async** | Long or no idle timeout while queued (architecture doc §8.4's queue mode), `backpressure: queue`, session may legitimately live for the duration of a large job |
| **Scheduled/system-triggered** (e.g., a nightly reconciliation agent run with no human on the other end) | No user JWT in the traditional sense — runs under a service identity with its own scoped entitlements, still tenant-scoped, still audited identically. Worth flagging explicitly so it isn't accidentally exempted from the auth model (architecture doc §6) just because there's no human present. |

The manifest (architecture doc §7) should declare which channels a tenant's tools/persona apply to, since a persona tuned for a chat UI ("concise, conversational") is often wrong for a system-triggered batch session that just needs structured output.

---

## 8. Session data model

Consolidating the identifiers and states above into the actual DynamoDB shape, sitting alongside (not duplicating) the checkpoint table from the memory doc.

```
DynamoDB: agent-sessions        (session lifecycle — this doc)
  PK = SESSION#{session_id}
  SK = META
  {
    session_id, thread_id, app_id, user_id, channel,
    manifest_version,                    # pinned at creation
    state: CREATED|ACTIVE|IDLE|PAUSED_APPROVAL|EXPIRED|CLOSED|ARCHIVED,
    created_at, last_active_at, expires_at (idle), absolute_expires_at,
    current_run_id | null,
    turn_count,
    jwt_reverify_after                   # §4.2 — re-check token past this point
  }

DynamoDB: agent-checkpoints      (run/turn execution state — memory doc §4.2)
  PK = SESSION#{session_id}
  SK = CHECKPOINT#{step_seq}
  ...(as specified in the memory doc)...

DynamoDB: agent-threads          (user-facing conversation projection — this doc)
  PK = THREAD#{thread_id}
  SK = TURN#{turn_seq}
  { role, content_summary_or_ref, session_id (which session handled this turn),
    channel, created_at }
```

Three tables, three purposes, deliberately not collapsed: **sessions** answer "is this authorization scope still valid and what's its current state," **checkpoints** answer "if this run dies right now, where does it resume," **threads** answer "what does the user see as their conversation history." A read for a chat UI's history view hits `agent-threads` only — it should never need to reconstruct history by reading every checkpoint, which is both slower and exposes internal execution detail (tool-call ledgers, retry noise) that has no business in a user-facing transcript.

---

## 9. Rate limiting and budgets at the session level

Distinct from the tenant-level rate limiting already specified (architecture doc §8), a session carries its **own** budget, reset per turn but bounded across the session's life:

- **Per-turn budget** (architecture doc §5.3 step 10): max tool calls, max tokens, wall-clock deadline — already specified, restated here because it's a session-scoped counter that resets each turn.
- **Per-session cumulative ceiling** (new): even within tenant-level quota, a single session running an unusually large number of turns (a runaway client, a scripted abuse pattern) should hit a session-level ceiling — total turns, total tool calls, total cost — before it's forced to close and a new session (with fresh scrutiny at creation) is required. This is a second line of defense behind tenant-level limiting, catching abuse concentrated in one identity rather than spread across a tenant.
- **Concurrent-session cap** (§5.2) is the third independent lever — bounding how many of these budgets can be simultaneously accumulating for one user.

---

## 10. Observability specific to sessions

Extending the architecture doc's telemetry (§16) with session-lifecycle-specific signals:

| Metric | Why |
|---|---|
| Sessions created / closed / expired per tenant per hour | Baseline traffic shape; a spike in `EXPIRED` (vs `CLOSED`) suggests a client isn't closing sessions cleanly |
| Idle-to-active ratio | High idle-session count relative to active suggests the idle timeout is too generous, or a client is polling/holding sessions open unnecessarily |
| `PAUSED_APPROVAL` age distribution | Long tail here is an operational signal — approvals aren't being answered, not a technical failure |
| Rejected-concurrent-turn rate (§5.1) | High rate suggests a client bug (double-submit) rather than genuine user behavior |
| Session-level budget-ceiling hits (§9) | Early signal for abuse or a runaway integration, before it shows up as a tenant-level rate-limit problem |
| Cross-channel thread continuations (§6.3) | Product signal — are users actually moving across channels, useful for prioritizing that continuity investment |

Every session-state transition (§4.1) is a ledger event, same stream as the tool-call ledger (architecture doc §16) — a session's full lifecycle should be reconstructable from the audit trail alone, same standard applied to every other piece of this system.

---

## 11. Failure-mode checklist (extends architecture doc §10 and memory doc §7)

| Failure | Handling |
|---|---|
| Two requests race to start a turn on the same session | Conditional `IDLE→ACTIVE` write; loser gets "turn in progress," not silently queued (§5.1) |
| Client disconnects mid-stream (network, not crash) | Run continues server-side to next checkpoint; client reconnects and resumes/reads result (§6.2) |
| Session outlives its JWT's real validity | `jwt_reverify_after` forces re-verification past a threshold, not just at creation (§4.2) |
| User opens the same thread on two channels | New session per channel; history rehydrated from `agent-threads`, not from the other channel's session checkpoint (§6.3) |
| Approval sits unanswered for days | Own timeout clock, independent of idle timeout; sweep re-notifies or auto-declines per manifest (§4.2, §4.3) |
| Sessions never expire, quietly costing storage/quota | Active sweep, not lazy-check-only; releases held rate-limit reservations and locks on expiry (§4.3) |
| One user opens unbounded concurrent sessions | Per-user concurrent-session cap enforced at creation (§5.2) |
| Runaway session racks up excessive turns/cost | Per-session cumulative ceiling, independent of tenant-level and per-turn budgets (§9) |
| Batch/system session has no human JWT | Explicit service-identity path, still tenant-scoped and audited, not silently exempted (§7) |

---

## 12. What NOT to build yet

- **No cross-device live sync** (seeing a session update in real time on a second open device) — channel continuity via thread rehydration (§6.3) covers "pick up where you left off," which is the actual requirement; live multi-device sync is a materially harder real-time-sync problem with no signal yet that it's needed.
- **No session priority tiers / VIP fast-lanes** beyond what tenant-level fairness already provides (architecture doc §8.6) — add only if a specific tenant need emerges, per the architecture doc's general discipline against speculative infrastructure.
- **No custom per-user session-timeout overrides** in v1 — timeouts are manifest-level (per tenant), not per-user; per-user overrides are a real feature some domains will eventually want but they multiply the state space for a benefit that hasn't been demonstrated yet.

---

*This doc assumes the session identity model (§2, §3) as the anchor everything else in the system hangs off — the checkpoint schema in the memory doc and the tenant-scope enforcement in the architecture doc both key off `session_id` as defined here. If this identity model changes later, both other docs need a corresponding review.*
