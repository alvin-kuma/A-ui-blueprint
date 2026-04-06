# Product Brief

## Working Name

AI Workbench

## One-Line Positioning

An AI-native multi-agent workspace for code, files, automation, knowledge, and media generation, with a strong local/remote execution model and a UI that makes agent orchestration visible and easy.

## Why This Product Exists

Current products split the experience in the wrong places:

- AionUi is strong on workspace, remote access, and automation, but feels overloaded and not pure enough in product focus.
- Cherry Studio is strong on models, memory, and knowledge, but weaker for serious file/code operation inside a working folder.
- Claude-style agent products are strong at coding and agent execution, but weaker as a broader product platform for UI-managed automation, plugins, remote access, and media workflows.
- Zed is a powerful AI code editor, but it is editor-first and too heavy as the base for a broader AI workbench product.

The new product should combine:

- AionUi's workspace-oriented AI operation
- Cherry's memory and knowledge layering
- Claude-style agent runtime and subagent execution
- Zed-like thread and agent panel clarity

## Product Vision

Build a comprehensive AI workbench where users can:

- work in a real folder or workspace
- interact with one or more agents in a visible task tree
- create subagents from the UI, not from hidden config files
- connect many model providers and authentication methods cleanly
- use files, terminals, browsers, OCR, knowledge, and plugins in one place
- automate recurring workflows
- access the workspace remotely
- generate not only code and documents, but also images and video

## Product Principles

1. Agent-first, not chat-first.
2. Workspace-first, not floating conversation-first.
3. UI-manageable, not config-file-only.
4. Modular and future-proof, not provider-coupled.
5. Observable and debuggable, not magical.
6. Strong local execution with optional remote extension.
7. Knowledge and memory are separate systems with clear boundaries.

## Target Users

### Primary

- developers
- technical product builders
- AI power users
- solo builders using AI as a working partner

### Secondary

- operations and automation users
- content and report generation users
- users who need mixed workflows: code + docs + web + media

## Core Jobs To Be Done

1. Work with AI on a real project folder, not just in chat.
2. Let one main agent orchestrate several specialized subagents.
3. Save and continue long-running work across sessions.
4. Pull useful session output into memory or knowledge automatically.
5. Build repeatable automations from successful agent workflows.
6. Use different models for different jobs without changing product flow.
7. Remotely access and monitor active jobs and workspaces.
8. Produce deliverables: code, docs, reports, images, and video.

## What The Product Must Do

### Workspace

- open a local or remote workspace
- browse files and folders
- preview generated artifacts
- review diffs and changes
- track agent-touched files
- support multiple workspaces

### Agent Runtime

- create threads bound to a workspace
- run a main agent per thread
- create subagents from the UI
- assign each agent a role, tools, model, permissions, and memory scope
- show task tree, state, outputs, and failures
- allow interruption, retry, resume, and handoff

### Model Access

- support hosted login flows
- support API key flows
- support service account JSON upload
- support AK/SK credential formats
- support custom OpenAI-compatible gateways
- support local model endpoints
- support capability detection per model

### Memory

- transcript persistence
- session summaries
- long-term memory records
- agent-scoped notes
- project-scoped notes
- user-scoped preferences

### Knowledge

- create knowledge bases from files, URLs, directories, notes, transcripts, and artifacts
- search and retrieve knowledge during agent execution
- move selected session content into knowledge intentionally
- optionally auto-ingest high-value outputs into knowledge

### Automation

- create scheduled tasks
- create event-triggered tasks
- define retry and escalation rules
- support keepalive and watchdog workflows
- support error monitoring and auto-fix jobs

### Remote

- remote web access
- remote notifications
- remote task monitoring
- limited remote control for approved actions

### Plugins and Extensions

- plugin SDK
- plugin marketplace later
- tool plugins
- provider plugins
- workflow plugins
- MCP integration

### Media

- image generation
- video generation
- media job queue
- asset preview and version tracking

## What V1 Should Include

V1 should be focused and build the right core.

### V1 Scope

- workspace-based thread UI
- one main agent plus UI-created subagents
- unified model gateway
- unified credential system
- transcript persistence and session summary
- basic long-term memory
- basic knowledge base
- file tools, shell tools, browser tools
- scheduled tasks
- remote web access basic version
- artifact management
- plugin-ready architecture

### V1 Exclusions

- full marketplace
- enterprise admin layer
- multi-tenant org management
- polished social channels integrations
- advanced media pipeline orchestration
- highly customized mobile app

## What V2/V3 Can Add

- image/video workflow studio
- advanced plugin marketplace
- team collaboration and shared workspaces
- advanced memory extraction policies
- agent templates marketplace
- multi-step workflow builder
- channel integrations like Telegram, Lark, DingTalk
- enterprise deployment mode

## Main Product Areas

1. Home
2. Workspace
3. Threads
4. Agents
5. Tasks
6. Knowledge
7. Memory
8. Artifacts
9. Automations
10. Remote
11. Plugins
12. Settings

## Important Entities

### Workspace

A local or remote project environment where agents can work.

### Thread

A user-facing conversation and execution context inside one workspace.

### Run

A single execution cycle inside a thread.

### Agent Profile

A reusable definition of an agent:

- name
- role
- default model
- tool permissions
- memory scope
- output style

### Task

A unit of asynchronous work that may be run by a main agent or subagent.

### Artifact

Any generated output:

- code diff
- file
- document
- image
- video
- report

### Memory Record

A long-term reusable fact, preference, or rule.

### Knowledge Base

A retrievable collection of ingested material.

### Credential Profile

A saved authentication configuration for one provider.

## Key Workflows

### Workflow 1: Main Agent With Subagents

1. User opens a workspace
2. User starts a new thread
3. User gives a goal
4. Main agent analyzes and proposes a plan
5. User approves or edits
6. Main agent creates subagents from the UI
7. Subagents execute specialized tasks
8. Results return to the main thread
9. User reviews changes and artifacts
10. Useful output can be saved to memory or knowledge

### Workflow 2: Session To Knowledge

1. User finishes a useful thread
2. User selects messages, outputs, or artifacts
3. User chooses "Save to Knowledge Base"
4. System cleans, chunks, tags, embeds, and stores
5. Future threads can retrieve that knowledge

### Workflow 3: Automation From Success

1. User completes a successful workflow
2. User clicks "Turn into Automation"
3. System converts the thread or task pattern into a scheduled or triggerable workflow
4. User defines schedule, retry policy, alert policy, and scope

### Workflow 4: Provider Login

1. User creates a credential profile
2. User chooses auth type
3. System shows provider-specific UI
4. System validates capability and model availability
5. User assigns the profile to one or more agents

## UX Requirements

- the user must always know which agent is doing what
- the user must always know which files were touched
- the user must always know which model and credentials are being used
- tool permissions must be visible and editable
- long-running tasks must be resumable and inspectable
- no important capability should require hand-editing hidden config files

## Success Metrics

- time to first successful agent run
- time to first subagent creation
- first-token latency
- task completion rate
- model connection success rate
- automation creation rate
- knowledge retrieval usefulness
- user trust in tool permission flow

## Product Summary

This product should be a modular AI workbench, not just a better chat app.
The core value is not model access alone; it is visible, controllable, repeatable AI work inside real workspaces.
