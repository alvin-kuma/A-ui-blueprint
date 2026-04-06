# Architecture

## Architecture Goal

Build a flexible AI workbench that can evolve with fast-moving AI ecosystems without forcing large refactors when adding:

- new model providers
- new auth methods
- new tools
- new agent types
- new memory extraction rules
- new knowledge ingestion rules
- new media capabilities

## High-Level Principle

Freeze the business core.
Keep the integrations replaceable.

## Stable Core

These concepts should remain stable:

- Workspace
- Thread
- Run
- Task
- AgentProfile
- Artifact
- MemoryRecord
- KnowledgeBase
- CredentialProfile

## Fast-Changing Edge

These should be plug-compatible:

- model providers
- auth methods
- tool providers
- media backends
- remote transport adapters
- plugin packages
- workflow triggers

## Suggested Monorepo

```text
apps/
  web/
  desktop/
  server/
  worker/

packages/
  shared/
  agent-runtime/
  model-gateway/
  credential-broker/
  tool-runtime/
  memory/
  knowledge/
  workflow/
  plugin-sdk/
  ui-kit/
```

## Layered Model

### 1. App Shell

Responsibilities:

- render UI
- maintain client state
- subscribe to streams
- launch user actions

Must not:

- implement provider logic
- implement tool logic
- implement memory extraction logic

### 2. Agent Runtime

Responsibilities:

- thread lifecycle
- run lifecycle
- task tree
- subagent orchestration
- approvals
- checkpoints
- summaries

This is the product heart.

### 3. Capability Layer

Abstract AI capabilities instead of provider APIs.

Suggested capabilities:

- chat
- tool_call
- embedding
- image_generation
- video_generation
- speech
- reasoning

### 4. Provider Adapters

Each provider implements one or more capabilities.

Examples:

- OpenAI adapter
- Anthropic adapter
- Gemini adapter
- OpenRouter adapter
- Ollama adapter
- Internal gateway adapter

### 5. Credential Broker

A unified auth and secret management layer.

Supported auth types:

- oauth_redirect
- api_key
- service_account_json
- ak_sk
- access_token
- custom_headers
- external_cli
- local_endpoint

### 6. Tool Runtime

All tools are registered and permissioned here.

Examples:

- file read/write/edit
- shell
- browser
- search
- OCR
- office
- MCP tool bridge
- media generation tool

### 7. Memory and Knowledge Pipeline

Separate transcript, summary, long-term memory, and knowledge base.

#### Memory layers

- Transcript store
- Session summary
- Long-term memory
- Agent notes

#### Knowledge layer

- ingestion jobs
- chunking
- tagging
- embedding
- retrieval

### 8. Workflow Engine

Responsibilities:

- scheduled jobs
- trigger-based jobs
- retries
- escalation
- keepalive and watchdog
- media rendering queues

## Data Flow

### Message Send Flow

```text
UI -> Thread Controller -> Agent Runtime -> Model Gateway -> Stream Bus -> UI
```

### Tool Call Flow

```text
Agent Runtime -> Tool Runtime -> Permission Check -> Tool Executor -> Event Log -> UI
```

### Subagent Flow

```text
Main Thread -> Task Creation -> Subagent Run -> Result Artifact -> Parent Thread
```

### Session To Knowledge Flow

```text
Thread/Run/Artifact -> Ingestion Job -> Clean -> Chunk -> Tag -> Embed -> Knowledge Base
```

## Key Tables

### workspaces

- id
- name
- type
- root_path
- remote_config
- created_at
- updated_at

### threads

- id
- workspace_id
- title
- status
- summary
- current_agent_profile_id
- created_at
- updated_at

### runs

- id
- thread_id
- parent_run_id
- agent_profile_id
- model_profile_id
- status
- started_at
- ended_at

### tasks

- id
- thread_id
- parent_task_id
- run_id
- assigned_agent_profile_id
- status
- input
- output
- retry_policy
- created_at
- updated_at

### agent_profiles

- id
- name
- role_prompt
- default_model_id
- tool_policy
- memory_scope
- output_mode
- can_spawn_subagents

### credential_profiles

- id
- provider
- auth_type
- display_name
- secret_ref
- meta
- status
- validated_at

### model_profiles

- id
- provider
- external_model_id
- capability_flags
- credential_profile_id
- alias
- status

### artifacts

- id
- workspace_id
- thread_id
- task_id
- type
- path
- preview_meta
- created_at

### memory_records

- id
- scope_type
- scope_id
- type
- content
- tags
- source_thread_id
- source_run_id
- embedding
- created_at

### knowledge_bases

- id
- name
- description
- owner_scope
- config
- created_at

### knowledge_items

- id
- knowledge_base_id
- source_type
- source_ref
- chunk_text
- tags
- embedding
- metadata
- created_at

### automations

- id
- name
- trigger_type
- trigger_config
- workflow_definition
- retry_policy
- status

## Important Design Decisions

### Decision 1: Transcript Is Not Knowledge Base

Keep transcript persistence separate from knowledge.
Knowledge ingestion should be explicit or policy-driven, not automatic by default.

### Decision 2: Credential Profiles Are First-Class

Do not bury credentials inside provider settings.
Credentials must be reusable, inspectable, and validated independently.

### Decision 3: Agent Profiles Are UI Entities

Users must manage agents in the UI, not in hidden files.

### Decision 4: Tasks Are First-Class

Subagent work should appear as tasks, not invisible background magic.

### Decision 5: Capability Detection Over Provider Assumption

Never assume a provider supports all features.
Detect and expose capabilities clearly.

## Suggested Tech Stack

- Frontend: React + Vite + TanStack Query + Zustand
- Desktop: Electron
- API: Fastify
- Streaming: SSE first, WebSocket where necessary
- Queue: BullMQ + Redis
- Primary DB: Postgres
- Vector: pgvector
- Blob/File: local filesystem first, object storage later
- Auth: local auth plus OAuth/provider auth

## Extensibility Strategy

To stay flexible, new features should map to one of these extension points:

- new provider adapter
- new auth handler
- new tool
- new ingestion processor
- new workflow trigger
- new artifact type
- new capability handler

If a feature cannot fit one of these extension points, the abstraction is probably wrong.
