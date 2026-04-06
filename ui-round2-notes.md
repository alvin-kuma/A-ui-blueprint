# UI Round 2 Notes

## This Round

This round turns the first-pass concept into a clearer product structure:

- the main workbench stays thread-first
- editor and preview become explicit child pages
- the right-side task tree becomes stronger and always visible
- subagent creation remains a drawer
- theme and font switching become first-class UI concepts

## Files

- `ui-main-workbench-v2.html`
- `ui-editor-studio.html`
- `ui-agent-control-center.html`

## Key Decisions Locked In

### 1. Thread First, Not Chat Only

The center of the product is still the main thread.
But the thread now clearly opens into work subpages:

- editor / preview
- diff / review
- agent control
- session to knowledge actions

### 2. Multi-Agent Is Visible, Not Hidden

The right panel in the main workbench is now stronger.
Task tree, child agent states, and routing roles are always visible.

### 3. Drawer-Based Agent Creation Stays

Subagents are still created by a drawer, not a complex modal wizard.
This keeps agent spawning lightweight and in-flow.

### 4. Theme And Font Are Product-Level Settings

The top bar now already shows theme and font switching slots.
That means the visual system can grow without redesigning the layout later.

## What Still Needs Design

The next screen group should probably cover:

1. provider + credential setup
2. knowledge base and memory center
3. automation builder
4. remote monitoring / keepalive view
5. media generation workspace

## What To Confirm Next

1. Should editor / preview be a single page with tabs, or two separate pages?
2. Should the right-side task tree in the main workbench also show agent logs inline?
3. Should knowledge actions live both in the message toolbar and the page tab row?
4. Do you want Agent Control Center to also show credential health and provider quotas?
