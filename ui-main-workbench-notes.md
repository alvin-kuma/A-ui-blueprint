# Main Workbench Notes

## This Screen

This is the first-pass main desktop workspace screen for the new AI Workbench product.

## Why This Layout

The screen is split into four clear jobs:

- left rail: global navigation
- left sidebar: workspace state, files, artifacts, memory opportunities
- center: main thread and execution flow
- right: task tree, active agents, review state

This solves the biggest current pain:

- chat is no longer detached from real work
- multi-agent work is visible
- subagent creation is visible
- knowledge and memory actions are close to the thread

## Key Product Decisions Shown Here

### 1. Workspace First

The first thing the user sees is not a chatbox.
It is the active workspace and current execution state.

### 2. Multi-Agent Visible By Default

The right panel always exposes the task tree and active agents.
This makes subagents a visible product primitive.

### 3. Session To Knowledge Is In-Flow

The left and bottom areas both expose session-to-knowledge actions.
This keeps knowledge creation close to execution.

### 4. Subagent Creation Is UI-First

The floating drawer shows how users should create and configure subagents without editing hidden config files.

## Things To Confirm Together

1. Do you like this 4-zone layout?
2. Is the right-side task tree strong enough, or should it be even bigger?
3. Do you want the center area to stay thread-first, or should preview/editor share more space there?
4. Do you like the warm editor-console visual style, or do you want a colder, more engineering-heavy style?
5. Should the subagent flow stay as a side drawer, or become a multi-step modal wizard?

## Recommended Next Design Pass

If this direction is roughly right, next round should design:

1. provider and credential setup screen
2. memory and knowledge screens
3. automation builder
4. remote monitoring screen
