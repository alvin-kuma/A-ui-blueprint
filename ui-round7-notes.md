# UI Round 7 Notes

## Added This Round

- direct media generation support inside `ui-media-generation-workspace.html`
- stronger media capability mapping inside `ui-provider-credentials.html`

## What Changed

The product no longer implies that media work must always start as a full workflow project.

It now clearly supports both:

1. `Workflow Project`
   for script -> storyboard -> render -> review pipelines

2. `Quick Generate`
   for single-shot image, video, or voice generation with explicit provider, model, and version selection

## Why This Matters

Users often need both:

- deep production pipelines
- fast one-off generation

If the product only supported one of these well, media would feel bolted on instead of native.
