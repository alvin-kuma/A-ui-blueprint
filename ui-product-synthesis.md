# UI Product Synthesis

## Goal

This document maps the strongest product ideas from the four reference projects into the new UI structure, so we do not miss foundational entry points and later force a redesign.

## AionUi -> What We Keep

- visible multi-agent collaboration
- lead / member role clarity
- concurrent agent outputs that users can actually see
- automation, remote, and workspace-aware product ambition

### UI Landing

- `ui-team-board.html`
- right-side task tree in `ui-main-workbench-v2.html`
- drawer-based subagent creation

## Cherry Studio -> What We Keep

- provider breadth and multi-model onboarding
- proper memory and knowledge separation
- rich content / knowledge workflows instead of chat-only UI
- OCR / file / external source mindset

### UI Landing

- `ui-provider-credentials.html`
- `ui-memory-knowledge-center.html`
- quick knowledge extraction actions in the workbench

## Claude / cc2 -> What We Keep

- thread / run / task mental model
- strong file and tool execution posture
- agent memory scope and structured result flow
- plan / review / edit as first-class flows

### UI Landing

- thread-first main workbench
- Editor Studio as a child page, not a separate disconnected product
- structured task tree and result merge actions

## Zed -> What We Keep

- editor-integrated agent workflow
- thread persistence and recoverable work sessions
- panelized productivity rather than random floating windows
- agent work tied to files, diffs, and workspace state

### UI Landing

- `ui-editor-studio.html`
- workbench + studio split
- future remote / review / diagnostics panels

## Media Layer -> What We Add

- script-to-storyboard workflow
- direct image / video / voice generation
- provider-aware render queue
- remote GPU execution
- artifact writeback into thread and knowledge

### UI Landing

- `ui-media-generation-workspace.html`
- `ui-provider-credentials.html`
- `ui-remote-keepalive-center.html`
- `ui-memory-knowledge-center.html`

## Core Product Views We Now Need

1. Main Workbench
2. Team Board
3. Editor Studio
4. Agent Control Center
5. Provider / Credential Center
6. Memory / Knowledge Center
7. Automation Builder
8. Remote / Keepalive Center
9. Settings / Theme System
10. Media Generation Workspace
11. Review / Diagnostics Panel
12. Publishing / Share Center
13. Mobile / Remote Access

## Design Rule

If a capability is strategically important, it must have a visible home in the UI.

Do not hide core product powers in:

- config files
- undocumented commands
- hidden drawers without navigation
- one-off developer-only screens

If we fail this rule, the product will drift back toward the same problems we already dislike in the reference apps.
