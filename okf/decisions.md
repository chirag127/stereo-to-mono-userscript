---
type: Reference
description: Design decisions evident in the StereoToMono code.
tags: [decisions, userscript]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Mono via a GainNode with explicit channel count 1, not a ChannelMerger.
- Disable keeps the graph and sets gain to 0, since a source node cannot be recreated for the same element.
- Off by default; toggled from the userscript menu only. No persisted state.
- YouTube embeds are excluded through `@exclude`.
- Iframe players are out of scope.
