# Slack Agent Builder Challenge — Plan: "Cortex-Triage for Slack"

## 0. Verdict up front

Build a **real Slack agent** (Bolt app / Agent Builder) that lives inside Slack and uses
**MCP server integration** to call into your existing Lemma pod (`cortex-triage`). The pod's
triage/severity/fix-suggestion/release-notes logic is reused almost entirely; what's net-new
is the Slack-facing surface and the MCP bridge between them. This is not a reskin — it's the
genuinely hardest 20% of the original project (orchestration + judgment logic) saving you
the hardest 20% of *this* hackathon, so two people can spend 4–5 days on the part that's
actually scored: the Slack agent itself.

Tracks this fits: **New Slack Agent** (primary) and **Slack Agent for Organizations** (if you
want to push for Marketplace submission — optional, see §6).

---

## 1. What already exists (verified, in `c:\Users\HP\Documents\gappyai\cortex-triage\`)

- Tables: `issues`, `bugs` (FK→issues), `fixes` (FK→bugs), `release_notes`.
- Agents: `triage-agent` (classify + severity score), `fix-suggester`, `release-notes-writer`.
- Workflows: `triage-issue` (intake→triage→suggest→persist→owner/jira/notify/incident/auto-resolve),
  `compile-release-notes`, `escalate-incidents`, `poll-github-issues`.
- Functions already include `notify_owner_slack` — there's already a one-way Slack *notification*
  hook, which tells you the team already validated "Slack is a relevant surface" for this data.
- Deployed to Lemma cloud (org `advika-hackathon`, pod `cortex-triage`), with a working HTML
  operator UI at `cortex-board.apps.lemma.work`.

This logic stays almost untouched. We are not rewriting triage/scoring/fix-suggestion — we're
giving Slack a way to call it and a way to display the result.

---

## 2. What's net-new (the part judges score)

### 2a. MCP server (the bridge)
A small MCP server (Node or Python, whichever you're both faster in) that exposes a handful of
tools backed by Lemma's existing API/SDK:

- `triage_bug_report(title, body, source, url, reporter)` → runs `triage-issue` workflow,
  returns severity, bug_type, fix_suggestion, bug_id.
- `get_bug(bug_id)` → reads the `bugs`/`fixes` tables for a status check.
- `list_open_bugs(severity?)` → query for a digest/standup view.
- `compile_release_notes(since?)` → runs `compile-release-notes` workflow.

This is a thin wrapper: each MCP tool just calls the Lemma SDK/REST endpoint for the
corresponding workflow/table, the way your `cortex-board` HTML UI already does via
`client.workflows.runs.create` / `client.datastore.query`. Reuse that calling pattern.

### 2b. Slack agent (the actual submission)
Built with Bolt SDK (or Agent Builder if a no-code path covers it faster — test both early,
pick whichever gets you to a working slash command fastest):

- **`/report-bug <description>`** slash command, or a message shortcut ("Triage this") on any
  message — takes the raw text, calls the MCP `triage_bug_report` tool, posts back a Block Kit
  card: severity badge (P1 red / P2 orange / P3 grey), bug type, one-line fix suggestion,
  "View full triage" + "Open Jira ticket" buttons.
- **`/release-notes`** slash command — calls `compile_release_notes`, posts a formatted draft
  to the channel for review.
- Optional stretch: a scheduled daily digest message ("3 new P1s today") using `list_open_bugs`.

### 2c. RTS API (optional, only if time allows)
If you want to also touch Real-Time Search: use it so the triage agent can pull recent related
messages/threads in the channel as context before classifying ("is this a duplicate of what
Dana reported Tuesday?"). This is a genuine "wouldn't be possible without it" use — skip if
time-constrained, MCP alone already satisfies the technology requirement.

---

## 3. Why this is impactful (for the "Potential Impact" judging criterion)

- **Real workflow problem, not a wrapped chatbot**: bug reports land in Slack threads constantly
  and get lost or re-triaged manually by whoever's online. This agent does the triage at the
  point of report, in the same channel, with zero context-switching — judges explicitly call
  out "solve a real, specific workflow problem inside Slack" as the bar.
  See the inspiration section: `c:\Users\HP\Documents\slack` conversation context / hackathon resources.
- **Wouldn't be possible without MCP**: the severity scoring and fix suggestion require
  multi-step reasoning + persistence across tables — that's exactly what an MCP-backed external
  system is for, versus a single-shot Slack AI prompt.
- **Adoption story for orgs**: any team running both Slack and an issue tracker (most teams)
  is the addressable audience — this isn't a novelty demo, it's a tool a real eng team would
  install Monday morning.

---

## 4. Build plan (2 people, ~4–5 days)

| Day | Person A (Slack-side) | Person B (MCP/backend-side) |
|---|---|---|
| 1 | Slack app scaffold (`slack create agent` or Bolt init), sandbox setup, manifest, OAuth scopes | Stand up MCP server skeleton, wire `triage_bug_report` to existing `triage-issue` workflow via Lemma SDK |
| 2 | `/report-bug` slash command end-to-end (plain text reply first, no Block Kit yet) | Wire `get_bug`, `list_open_bugs`, `compile_release_notes` tools |
| 3 | Block Kit card design (severity badge, buttons), message shortcut variant | Error handling, auth between Slack app and MCP server, test with messy/real-world bug text |
| 4 | "Open Jira ticket" button action, polish UI, daily digest (stretch) | Architecture diagram, README, deployment to sandbox-reachable host |
| 5 | Record 3-min demo video, write project description, double-check sandbox access for `slackhack@salesforce.com` + `testing@devpost.com` | Same — joint review |

---

## 5. Submission checklist (per the official resources)

- [ ] Text description of features/functionality
- [ ] ~3-minute demo video (first 60 seconds must show it working — judges spend 5–7 min/project)
- [ ] Architecture diagram (Slack app ↔ MCP server ↔ Lemma pod ↔ tables)
- [ ] URL to Slack developer sandbox, with access granted to `slackhack@salesforce.com` and `testing@devpost.com`
- [ ] If pursuing "Slack Agent for Organizations": Slack App ID + Marketplace submission before deadline (skip unless you have spare days — Marketplace review/guidelines add real overhead)

---

## 6. Open decision: Bolt SDK vs Agent Builder

Recommend prototyping both for ~1 hour on day 1 before committing:
- **Agent Builder**: faster for the AI-conversation parts, less control over Block Kit/buttons.
- **Bolt SDK (Python, since Lemma SDK and your existing functions are Python)**: more control,
  reuses your team's existing Python familiarity from the Lemma pod, easier to call MCP tools
  directly from your own server code instead of through a no-code binding layer.

Lean Bolt SDK + Python given your team already has working Python around the Lemma functions —
but confirm with a quick spike before locking in, since Agent Builder might cut a day off if its
MCP support is solid out of the box.
