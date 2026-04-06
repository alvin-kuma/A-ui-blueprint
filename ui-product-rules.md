# UI Product Rules

## Purpose

This document defines the rules that keep the product from feeling like a pile of borrowed features.

The goal is not to make every page look identical.
The goal is to make every page feel like it belongs to the same product.

## Product North Star

This is a workspace-first AI workbench.

It is not:

- a chat app with random tools
- a model launcher with too many settings
- a multi-agent gimmick board
- a code editor with AI stapled onto it

It must always feel like one coherent system for:

- doing work
- coordinating agents
- editing files and artifacts
- managing models and credentials
- building knowledge
- running automation and remote tasks
- producing media artifacts without leaving the system

## Core View Types

Every major screen must belong to exactly one of these types:

1. `Workbench`
   Main intent and execution center.

2. `Board`
   Multi-agent same-screen collaboration and debate.

3. `Studio`
   Deep editing, previewing, reviewing, and artifact work.

4. `Center`
   Governance and system-level management.

If a new screen does not clearly fit one of these four, the design is probably drifting.

## View Ownership

- `Main Workbench` owns the primary thread and task flow.
- `Team Board` owns multi-agent same-screen collaboration.
- `Editor Studio` owns file editing, preview, and diff work.
- `Agent Control Center` owns agent profiles, scopes, and permissions.
- `Provider / Credential Center` owns auth, model access, and capability health.
- `Memory / Knowledge Center` owns transcript, summary, long-term memory, and knowledge.
- `Automation Builder` owns schedules, event workflows, and remediation chains.
- `Remote / Keepalive Center` owns remote nodes, heartbeat, reconnect, and incident routing.
- `Settings / Theme System` owns visual language, density, fonts, and product grammar.
- `Media Generation Workspace` owns script, storyboard, render queue, and media artifact review.
- `Media Generation Workspace` also owns direct image / video / voice runs when the user does not need a full workflow project.
- `Review / Diagnostics Panel` owns findings, triage, remediation routing, and quality gates across domains.
- `Publishing / Share Center` owns formal publishing, quick share, approvals, redaction, audience rules, and published asset history.
- `Mobile / Remote Access` owns alerts, approvals, remote glance, and lightweight confirmation flows outside the desktop app.

## Interaction Rules

### 1. Pages for systems

Top-level product powers must have full pages.

Never hide strategic capabilities only inside:

- a settings subsection
- a command menu
- a drawer with no page home
- a developer-only screen

### 2. Drawers for lightweight creation

Use drawers for:

- creating agents
- adding credentials
- creating automations
- starting extraction jobs

Drawers should start work quickly.
They should not become full substitute dashboards.

### 3. Modals for confirmation only

Modals should only confirm, warn, or require explicit irreversible consent.

### 4. Thread remains the anchor

Outside of Team Board, the user must always be able to answer:

- what is the current main thread
- what is being worked on
- what changed
- where the result went

### 5. Results must flow somewhere

Every major output must have a visible destination:

- back to the thread
- into the workspace
- into the knowledge system
- into a follow-up task
- into automation or remote execution

If output does not clearly land anywhere, the UI is incomplete.

### 6. Providers expose capability, model, and version

For media and multimodal generation, the UI must not stop at "choose vendor".

Users need explicit control over:

- capability type
- model name
- model version
- output spec

Otherwise the system will feel opaque and hard to trust.

## Borrowing Rules

### From AionUi

Borrow:

- visible team collaboration
- strong sense of agent roles
- automation and remote ambition

Do not borrow:

- letting the whole product collapse into multi-column chat

### From Cherry Studio

Borrow:

- provider breadth
- knowledge and memory layering
- rich content workflow mindset

Do not borrow:

- a too-flat feature catalog where everything feels equally important

### From Claude / cc2

Borrow:

- thread / run / task mental model
- strong tool execution posture
- memory scope awareness

Do not borrow:

- over-indexing on terminal-native patterns for non-technical users

### From Zed

Borrow:

- editor-integrated workflow
- recoverable sessions
- panelized productivity

Do not borrow:

- making the whole product feel like an IDE first

## Visual Rules

### 1. Theme can vary, structure cannot

Themes, fonts, and density may change.
View hierarchy and responsibilities may not drift.

### 2. Warm by default, not messy by default

Warmth should come from:

- material depth
- restrained gradients
- confident typography

Not from:

- random colors
- inconsistent shadows
- decorative clutter

### 3. Density is intentional

Busy pages must still preserve:

- one main focal area
- one secondary support area
- one action layer

### 4. System language is shared

The same meanings should reuse the same UI patterns:

- thread state
- agent state
- provider health
- extraction actions
- remote incidents

## Governance Rule

Before adding any major feature, answer these:

1. Which view type owns it?
2. What is its visible home?
3. What object does it operate on?
4. Where do its outputs land?
5. Which existing page should link to it?

If these are not answered, do not design the feature yet.
