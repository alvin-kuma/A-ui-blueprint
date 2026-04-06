# Vibe Coding Rules

## Goal

Use AI to build fast without losing architectural clarity, product intent, or maintainability.

## Core Principle

AI is fast at generation.
It is weak at long-term coherence unless the repository provides structure.

So the repository must provide:

- product intent
- architecture constraints
- implementation boundaries
- validation checks
- progress memory

## Project Memory Bank

The repository should always contain these documents:

- `docs/product.md`
- `docs/architecture.md`
- `docs/implementation-plan.md`
- `docs/progress.md`
- `AGENTS.md`

### product.md

Defines:

- target users
- product goals
- scope
- non-goals
- workflows

### architecture.md

Defines:

- modules
- data model
- layer boundaries
- integration points

### implementation-plan.md

Defines:

- current milestone
- current slices
- acceptance criteria

### progress.md

Defines:

- what was done
- what changed
- what decisions were made
- what is blocked

### AGENTS.md

Defines:

- repo rules
- coding conventions
- module ownership
- how agents should work in this codebase

## Working Model

### Rule 1: Spec First

No feature starts with code.
Every feature starts with a short spec.

The spec must answer:

- what problem is being solved
- who uses it
- what success looks like
- what is not included

### Rule 2: Small Vertical Slices

Never ask AI to build a huge area in one pass.

Each slice should:

- touch one clear use case
- have one clear success condition
- be runnable or reviewable

### Rule 3: One Slice, One Validation

Every slice must have at least one validation method:

- manual acceptance step
- test
- screenshot target
- schema check
- lint/typecheck

### Rule 4: Stable Core, Flexible Edge

AI must not casually rewrite core domain entities once they exist.

Stable core includes:

- workspace
- thread
- run
- task
- agent profile
- memory
- knowledge
- credentials

### Rule 5: No Provider Logic In UI

UI cannot directly encode provider-specific behavior.
Provider behavior must live in adapters.

### Rule 6: No Hidden Config As Main UX

If a user-facing feature matters, it must exist in the UI.
Config files are allowed as advanced overrides only.

### Rule 7: Prompt Assets Are Code Assets

All reusable prompts must live in a structured prompt system, not scattered across UI files.

### Rule 8: All Long Tasks Are Tasks

Any operation that can take more than a moment must become a tracked task with:

- state
- logs
- retry
- cancellation

### Rule 9: Write Decisions Back

If a design decision is made during implementation, it must be written back to:

- `architecture.md`
- or `progress.md`

Do not leave important reasoning trapped in chat history.

### Rule 10: Keep AI On Rails

Every substantial AI implementation request should include:

- goal
- scope
- files/modules to touch
- files/modules not to touch
- validation method

## Recommended Build Loop

1. define feature slice
2. update spec
3. ask AI to implement only that slice
4. validate
5. review diff
6. write back decisions
7. move to next slice

## Review Standard

Every review should check:

- architecture fit
- accidental coupling
- data model leakage
- error handling
- permission safety
- future extensibility

## Agent Execution Contract

When using AI agents in this repo:

1. Do not bypass architecture layers.
2. Do not create parallel abstractions without approval.
3. Do not mix transcript, memory, and knowledge concerns.
4. Do not hardcode provider-specific auth into business logic.
5. Do not add hidden configuration for major user workflows.
6. Do not ship unobservable background magic.

## Coding Preferences

- prefer explicit interfaces
- prefer structured schema objects
- prefer evented flows for long-running work
- prefer simple module boundaries over clever abstractions
- prefer additive design over destructive rewrites

## Deliverable Shape

AI-generated work should usually produce one of:

- a spec
- a thin implementation slice
- a refactor with tests
- a reviewed diff
- a doc update

Avoid asking AI for giant mixed outputs.

## Repository Startup Checklist

Before serious implementation starts, create:

- monorepo structure
- product memory bank
- domain model definitions
- API schemas
- task/event model
- provider adapter interface
- credential profile model
- memory and knowledge boundaries

## Final Reminder

Vibe coding works best when the repo remembers what the chat forgets.
