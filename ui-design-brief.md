# UI Design Brief

## Design Goal

Design a desktop-first AI workbench UI for users who do real work with AI agents inside project workspaces.

The interface should feel:

- professional
- focused
- operational
- transparent
- modular

It should not feel like:

- a generic chatbot
- a bloated all-in-one dashboard
- a hidden-config power tool with poor discoverability

## Product Type

Desktop-first AI workbench with optional web remote access.

## Core UX Themes

1. Workspace-first
2. Thread-plus-task visibility
3. Multi-agent orchestration in plain sight
4. Fast access to artifacts, diffs, and knowledge
5. Clean provider/model switching
6. Strong execution confidence and observability

## Primary Screens

### 1. Home

Purpose:

- entry point into recent workspaces, recent threads, active tasks, and saved automations

Must include:

- recent workspaces
- recent threads
- active tasks
- quick create actions
- model/provider health summary

### 2. Workspace View

Purpose:

- the main operating surface

Must include:

- file tree
- editor or preview panel
- agent thread panel
- task panel
- artifact panel

The user should be able to:

- chat with the main agent
- add context from files
- review edits
- spawn subagents
- inspect task progress

### 3. Agent Thread View

Purpose:

- show messages, plans, tool calls, and agent state clearly

Must include:

- user messages
- assistant messages
- tool call groups
- checkpoints
- model and profile badge
- thread summary / compacted context state
- mention context picker

### 4. Multi-Agent Task View

Purpose:

- show main agent and subagents as a visible tree or graph

Must include:

- task tree
- task owner
- status
- tool usage summary
- files touched
- outputs
- retry / stop / resume controls

This is one of the most important differentiators.

### 5. Knowledge View

Purpose:

- manage knowledge bases and ingest content from files, URLs, notes, and sessions

Must include:

- knowledge base list
- source types
- indexing status
- search UI
- "save session to knowledge" flow

### 6. Memory View

Purpose:

- manage transcript history, session summaries, long-term memory, and agent notes

Must include:

- thread history
- memory records
- filters by scope
- controls to promote or demote memory

### 7. Automation View

Purpose:

- create and manage scheduled or event-driven workflows

Must include:

- automation list
- status
- schedule
- run history
- retry rules
- keepalive / watchdog options

### 8. Provider and Credentials View

Purpose:

- connect models cleanly

Must include:

- provider list
- auth type picker
- credential profiles
- validation result
- capability summary
- model import / sync

### 9. Plugin View

Purpose:

- manage plugins, tools, MCP integrations, and workflow extensions

Must include:

- installed plugins
- permissions
- plugin health
- enable/disable

### 10. Remote View

Purpose:

- monitor remote access sessions and running jobs

Must include:

- current remote endpoints
- active jobs
- alerts
- connection status

## Navigation Proposal

Use a left rail plus contextual panels.

### Global Left Rail

- Home
- Workspace
- Threads
- Tasks
- Knowledge
- Memory
- Automations
- Plugins
- Remote
- Settings

### Workspace Local Layout

Use a 3-column layout:

- left: file tree / workspace resources
- center: editor, preview, artifact review
- right: thread + task details

Allow collapsing each side.

## Critical Interaction Requirements

### Multi-Agent Creation

Subagent creation must be UI-first.

User flow:

1. click "Create Subagent"
2. choose role template or custom profile
3. choose model
4. choose allowed tools
5. choose memory scope
6. assign task
7. run

No hidden config editing should be required.

### Session To Knowledge

User flow:

1. select messages or outputs
2. click "Save to Knowledge"
3. choose knowledge base
4. choose tags and chunking preference
5. confirm

### Provider Authentication

The UI must support multiple auth modes:

- official login redirect
- API key entry
- JSON upload
- AK/SK form
- custom headers / gateway
- local endpoint

### Model Import

Users should be able to:

- refresh model list
- inspect provider capability
- map model aliases
- see validation failures clearly

### Long-Running Execution

The UI must clearly show:

- queued
- running
- waiting approval
- failed
- retrying
- completed

## Visual Style Direction

### Direction

An operational AI console with editor-grade polish.

### Avoid

- purple-on-white generic AI SaaS look
- oversized chat bubbles as the primary layout
- crowded dashboards with weak hierarchy
- playful design that hurts trust

### Prefer

- neutral but confident palette
- strong typography hierarchy
- panel-based layout
- visible state badges
- excellent diff and task readability

## Design Language

- desktop-first
- dense but readable
- technical and calm
- minimal decorative noise
- strong focus on execution state and artifacts

## Components That Need Attention

- thread message cards
- tool call cards
- task tree nodes
- agent profile chips
- model/provider selector
- file change review cards
- artifact cards
- knowledge ingest modal
- credential profile modal
- automation builder

## Responsive Expectations

### Desktop

Primary target.

### Tablet

Read-only and light operation support.

### Mobile

Remote monitoring first, not full editing first.

## Deliverables Needed From The UI Design Agent

1. product-level information architecture
2. primary user flows
3. desktop wireframes for key screens
4. component system directions
5. visual style proposal
6. one polished workspace screen
7. one polished multi-agent task screen
8. one polished provider setup flow

## Final Design Reminder

This is not just a prettier chatbot.
It is a serious multi-agent workspace product where code, files, knowledge, automation, and media workflows meet.
