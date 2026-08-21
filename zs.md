# Product story: Lemma

## Summary

Lemma is an open-source AI work platform for teams that want to turn AI from a productivity tool into a real operating system for work.

The project is designed around a simple idea: most AI tools can generate output, but real work needs shared state, permissions, workflows, approvals, integrations, and the ability to keep working over time. Lemma brings those pieces together in one system.

Instead of building a one-off chatbot, a separate database, a workflow engine, and a custom app, teams can create a pod: a self-contained environment for a person, a team, or a process. Inside that pod, AI agents can work with structured data, files, workflows, and people in a governed way.

---

## Why the product exists

The project description in the main repository is explicit: the exact software a team needs usually does not exist, and coding agents can now create it. But generated code is not yet working team software. It still needs:

- shared state
- permissions
- workflows
- approvals
- deployment
- a place for agents to keep working

Lemma supplies that missing system.

The result is a platform where humans and agents operate through the same state and workflows, instead of living in separate silos.

---

## What Lemma is

At a high level, Lemma is a platform for building and running AI-powered operational systems.

It combines:

- structured data in tables
- document and file memory
- AI agents with specific roles and permissions
- workflows that connect reasoning and action
- approvals for human decisions
- apps that expose the work to users
- integrations with messaging and collaboration surfaces
- portability through bundle export and import

The product is strongest when used as a system for real work rather than as a conversational assistant alone.

---

## Core concept: the pod

Everything in Lemma lives in a pod. A pod is a self-contained environment for one person, team, or process.

A pod contains:

- tables for typed business data
- files for playbooks, notes, and memory
- agents that carry roles and tool access
- workflows with decisions, loops, waits, and approvals
- permissions for humans and agents
- apps that present the work to users
- connectors and surfaces that bring work into existing communication tools

This is the product’s central design idea: an environment where the work, the people, and the AI all operate on the same shared foundation.

---

## What it can do

### 1. Manage real work with shared state

Instead of losing context between chats, Lemma stores work in structured and searchable forms.

Examples include:

- leads and customer tickets
- tasks and approvals
- expenses and receipts
- source material and research notes
- customer support threads and proposed responses

This gives agents a durable memory that can be reviewed, corrected, and extended by humans.

### 2. Run AI agents with access controls

Agents are not unmanaged assistants. They have:

- roles
- scoped permissions
- access to selected tables, files, and connectors
- tool grants
- approval-driven boundaries

This matters because business work depends on safety and accountability. The platform is designed so that agents can act, but only within the permissions granted to them.

### 3. Automate workflows with human checkpoints

Lemma supports workflows that mix:

- agent reasoning
- deterministic functions
- decision points
- loops and retries
- waits for external events
- human approval steps

This is important because many real jobs are not fully autonomous. They require human review, override, or escalation before final action.

### 4. Work across multiple communication surfaces

One of the key product differentiators is that the pod is not trapped in a single app. It can surface in tools teams already use:

- Slack
- Microsoft Teams
- Gmail
- Outlook
- Telegram
- WhatsApp

This means work can begin in a message, email, or chat, then be processed through the same underlying workflow and data model. The conversation is the interface; the pod is the shared system behind it.

### 5. Build custom apps on the same pod API

A pod can expose one or more apps, which are user interfaces for the job itself. The app is where a person reviews work, updates data, approves actions, and directs the next steps.

That makes Lemma more than a backend. It is also a platform for building tailored operational interfaces around specific business domains.

### 6. Export and reuse work as portable bundles

A pod can be exported as files and imported elsewhere. That enables:

- reuse across environments
- sharing with teammates
- packaging a working system as a deliverable
- building with coding agents and then moving that work into runtime

This is especially important for teams that want a repeatable way to create and ship operational AI systems.

### 7. Work with the coding agent you already use

The product explicitly supports coding agents such as:

- Claude Code
- Codex
- OpenCode
- Cursor
- Antigravity

This means building a pod is not limited to a custom toolchain. Teams can describe the system they want, have their coding agent author the structure, and then import it into Lemma for verification and operation.

---

## Who it is for

Lemma is designed for people and teams who need AI to do more than answer questions. It targets teams with real operational work, including:

- support and operations teams
- research teams
- project or workflow-heavy teams
- knowledge workers with recurring processes
- startup and internal-tool teams building custom systems
- users who want AI systems with controls, memory, and approval gates

It also works for individuals as a personal assistant with state and workflows, not just a chat wrapper.

---

## Example use cases

### Personal finance and admin

A user sends a receipt or voice note through WhatsApp or Telegram. An agent extracts the transaction, asks clarifying questions when needed, updates the ledger, and keeps the status current. A person reviews the result in an app and corrects categories when necessary.

### Research and investigation

Agents gather sources, extract claims, challenge weak evidence, and track a brief. The app shows sources, open questions, and evolving conclusions. A human can redirect the work or approve the final output.

### Customer support

New requests enter through email or chat. Lemma reads the context, prepares a response, checks policy, and waits for a human approval before sending. The same pod keeps the conversation history, customer records, and decision trail together.

### Internal operations

A team can create a pod for approvals, task intake, issue triage, or internal process automation. Agents can triage incoming work, suggest actions, and route edges to the right human when needed.

---

## The product value proposition

Lemma creates a bridge between AI-generated work and operational reality.

It turns AI from a tool that produces isolated output into a system that can:

- remember
- coordinate
- enforce rules
- integrate with communications
- ask for human input when needed
- persist work over time
- be reused and shipped as a bundle

This is the core promise of the product: not just conversational AI, but AI that can operate inside a real working system.

---

## Plain-English version

If you want the shortest description of the project, this is it:

> Lemma is a platform for building AI-powered work systems. It lets teams create pods with data, agents, workflows, approvals, apps, and integrations, so AI can help with real business work instead of just generating one-off responses.

---

## Where this fits in the repo

This project is organized around a product platform, not just a single app. The main repo includes:

- the backend API and worker system
- the frontend app
- the desktop runtime and local services
- the CLI and SDKs
- the product specification and scenario coverage
- the infrastructure needed to run pods and agents in real environments

That structure reinforces the product story: Lemma is a complete platform for running AI-driven work, not only a UI or a model wrapper.
