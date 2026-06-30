# Cortex-Triage for Slack — Submission Materials

## Architecture diagram (Mermaid — paste into mermaid.live to export as PNG)

```mermaid
flowchart LR
    User[Slack user] -->|natural language message| SlackApp[Cortex-Triage Slack App<br/>Bolt SDK, Socket Mode]

    SlackApp -->|MCP tool call: route_message| MCP[Cortex-Triage MCP Server<br/>Node + @modelcontextprotocol/sdk]
    MCP -->|runs route-message workflow| Router[slack-router agent<br/>Lemma LLM]
    Router -->|tool + args JSON| MCP
    MCP -->|decision| SlackApp

    SlackApp -->|MCP tool call: triage_bug_report /<br/>list_open_bugs / get_bug / decide_bug /<br/>compile_release_notes| MCP
    MCP -->|REST API| Lemma[(Lemma Backend<br/>cortex-triage pod)]
    Lemma --> Tables[(issues / bugs / fixes /<br/>release_notes tables)]
    Lemma --> Agents[triage-agent / fix-suggester /<br/>release-notes-writer]

    SlackApp -->|Real-Time Search API<br/>assistant.search.context| RTS[Slack workspace<br/>messages / files / channels]
    RTS -->|related discussion| SlackApp

    SlackApp -->|Block Kit cards + buttons| User
    SlackApp -.->|proactive digest, interval-driven| User
```

**Three technologies used:**
1. **MCP server integration** — the Slack app is an MCP *client*; it calls a dedicated MCP server that wraps the Lemma backend's triage/scoring/persistence workflows as tools.
2. **Slack AI capabilities** — intent routing isn't keyword matching; every message is classified by an LLM agent (via the MCP server) that picks the right tool and extracts arguments from free-form text.
3. **Real-Time Search API** — before showing a triage result, the agent searches the live workspace for related prior discussion and flags likely duplicates with a link back to the original message.

---

## Project description (for the submission form)

**Cortex-Triage** is a Slack agent that turns messy, free-form bug reports typed into a
channel into triaged, severity-scored, fix-suggested backlog items — without anyone
leaving Slack or filling out a form.

**What it does:**
- **Triage on natural language** — "the checkout page is broken, payments aren't going
  through" is enough. An LLM-routed agent classifies the message, calls the right backend
  tool, and a second agent scores severity (P1/P2/P3), suggests a first-pass fix, and
  persists the record — all inside a Block Kit card with one-click **Backlog / Defer /
  Close** actions.
- **Duplicate detection via Real-Time Search** — every new report is checked against
  recent workspace discussion; if something similar was already mentioned, the card links
  straight to that earlier message.
- **Backlog & release notes on demand** — "what's our P1 backlog" or "release notes for
  v1.2" run live queries/compilations against the same backend, no separate dashboard.
- **Proactive digest** — the agent pushes an unprompted backlog summary on its own
  schedule, not just on request.

**Why it's not "a chatbot wrapped in Slack":** the actual judgment work (severity scoring,
fix suggestion, duplicate awareness, persistence across a real schema of
issues/bugs/fixes/release_notes) happens in a standing backend system with its own agents
and automation (it also independently polls GitHub and opens Jira tickets), reached via a
proper MCP server — not a single LLM call pretending to be a workflow. The Slack agent is
the natural-language front door to that system, not the system itself.

**Tech stack:** Slack Bolt SDK (Socket Mode), a custom MCP server (Node,
`@modelcontextprotocol/sdk`), an LLM-backed routing agent, Slack's Real-Time Search API
(`assistant.search.context`), and a Lemma-hosted backend (agents + workflows + Postgres-backed
tables) for the actual triage logic.

---

## ~3 minute demo script

**0:00–0:15 — Hook (show the problem)**
"Bug reports land in Slack constantly, and they just... sit there until someone manually
triages them. Cortex-Triage does that the moment the message is typed."

**0:15–0:45 — Core triage flow**
Type: `triage this bug: checkout page is broken, payments aren't going through`
- Show the card appearing: severity badge, reasoning, fix suggestion, bug ID, action
  buttons.
- Click **Backlog** → show the confirmation.
- Narrate: "That's a real LLM call routing intent, a real severity-scoring agent, and a
  real database write — not a script matching keywords."

**0:45–1:15 — Duplicate detection (RTS)**
- Post a related message in a channel first ("login button on iOS Safari is broken").
- Then triage a similarly-worded bug.
- Point at the "Possibly related discussion found" block with the linked message.
- Narrate: "That's Slack's Real-Time Search API — it's checking live workspace context,
  not just our own database."

**1:15–1:45 — Backlog & release notes**
- Ask: `what's our P1 backlog look like`
- Ask: `release notes for v1.0`
- Show both responses.

**1:45–2:15 — Proactive digest**
- Trigger: `send the digest`
- Show the unprompted-style summary card.
- Narrate: "In production this fires on a schedule — the agent pushes insight, it doesn't
  just wait to be asked."

**2:15–2:45 — Architecture (screen-share the diagram)**
Briefly walk the diagram: Slack app → MCP server → Lemma backend, plus the RTS path.
Emphasize the agent is the front door to a standing backend, not the whole system.

**2:45–3:00 — Close**
"Cortex-Triage — bug triage that happens where the bug was reported, not in a separate
tool nobody opens."

---

## Submission checklist
- [ ] Record the demo video per the script above
- [ ] Export the Mermaid diagram as an image (mermaid.live → download PNG/SVG)
- [ ] Paste the project description into the Devpost submission form
- [ ] Track: **New Slack Agent**
- [ ] Grant sandbox/workspace access to `slackhack@salesforce.com` and `testing@devpost.com`
  (Slack workspace → Settings → Invite people, or Admin → Manage members)
- [ ] Double check the MCP server tunnel + bridge + watchdog are running before recording
