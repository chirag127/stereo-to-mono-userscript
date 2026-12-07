---
type: Architecture
description: How stereo-to-mono.user.js builds and toggles a mono Web Audio graph.
tags: [userscript, web-audio, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file: `stereo-to-mono.user.js` (version 1.1.2). It is an IIFE with no dependencies.

- `getCtx()` creates one shared `AudioContext` on demand and resumes it if suspended.
- `createGraph(el)` connects `MediaElementSource -> GainNode -> destination`. The gain node uses `channelCountMode = 'explicit'` and `channelCount = 1`, which downmixes to mono.
- `graphMap` maps each element to `{ source, gain, wasMuted }`.
- `enable()` sets gain to 1, mutes the element, scans for `video, audio`, and starts a `MutationObserver` on `document.body`.
- `disable()` sets gain to 0, restores `wasMuted`, and stops the observer. Graphs are kept, because a source node can be made only once per element.
- `destroyGraph(el)` runs when the observer sees a media element removed.
- `init()` runs at DOMContentLoaded and builds graphs for existing media, even while disabled.
- The only grant is `GM_registerMenuCommand` ("StereoToMono — Toggle mono").

## Caveats from the code

- [LIKELY] Because `init()` builds graphs with gain 0 while disabled, media present at load may be silent until mono is enabled. Not verified in a browser.
- [GUESS] Muting the element may also silence the source node in some browsers. Not verified.
- If `createMediaElementSource` throws `InvalidStateError`, the element is tracked with null nodes.
