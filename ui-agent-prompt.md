# UI Agent Prompt

Design a desktop-first AI workbench product called "AI Workbench".

This is not a generic AI chatbot. It is an AI-native multi-agent workspace for code, files, automation, knowledge, remote access, plugins, and media generation.

## Product positioning

The product combines:

- workspace-based AI operation like AionUi
- memory and knowledge layering like Cherry Studio
- strong coding-agent runtime and subagent execution like Claude-style agent products
- thread and agent panel clarity inspired by Zed

## Core product goals

1. Let users work inside a real workspace or folder.
2. Let users chat with a main agent and spawn subagents from the UI.
3. Make files, tasks, diffs, and outputs visible at all times.
4. Support multiple model providers and multiple authentication styles.
5. Support transcript persistence, session summaries, long-term memory, and knowledge bases.
6. Support scheduled workflows, remote access, plugin extensions, and later image/video generation.

## Product modules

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

## Must-have screens

1. Home dashboard
2. Main workspace screen
3. Agent thread screen
4. Multi-agent task tree screen
5. Knowledge base screen
6. Memory management screen
7. Automation builder screen
8. Provider and credentials setup screen
9. Plugin management screen
10. Remote monitoring screen

## Critical UX requirements

- Multi-agent creation must be UI-first, not config-file-first.
- Users must always know which agent is doing what.
- Users must always know which files were touched.
- Users must always know which model and credential profile are active.
- Long-running tasks must be visible, resumable, and reviewable.
- Saving session content into a knowledge base must be a clean, intentional flow.

## Authentication requirements

The product must support these auth flows in the UI:

- official login redirect
- API key
- service account JSON upload
- AK/SK credential input
- custom OpenAI-compatible gateway
- local model endpoint

## Layout direction

Use a desktop-first, panel-based layout.

Preferred main layout:

- left rail for navigation
- left panel for workspace tree / resources
- center panel for editor / preview / artifact review
- right panel for agent thread and task detail

## Visual direction

Make it feel like an operational AI console with editor-grade polish.

Avoid:

- generic AI chat product look
- oversized chat bubbles
- heavy purple branding
- noisy dashboards

Prefer:

- neutral confident palette
- sharp information hierarchy
- visible states and status indicators
- high readability for tasks, diffs, and artifacts

## Important component ideas

- message cards with tool call summaries
- task tree with parent/child agents
- agent profile chips
- model and provider selector
- diff review cards
- artifact browser
- knowledge ingestion modal
- credential profile setup modal
- automation timeline / scheduler

## Deliverables

Please provide:

1. information architecture
2. user flow map
3. wireframes for the key screens
4. component system recommendations
5. a visual direction proposal
6. one polished workspace screen
7. one polished task-tree screen
8. one polished provider setup flow

## Additional note

This product should look serious, extensible, and trustworthy. It should feel powerful without feeling chaotic.
