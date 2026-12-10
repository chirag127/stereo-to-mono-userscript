# stereo-to-mono

StereoToMono is a userscript that downmixes stereo audio to mono on any page.
It finds `<video>` and `<audio>` elements and routes each through a Web Audio
`GainNode` with `channelCount = 1`. You turn it on and off from the
userscript manager menu ("StereoToMono — Toggle mono").

This repo is a child of the `chirag127/userscripts` collection. The collection
installs it from the raw `main` URL.

## Layout

- `stereo-to-mono.user.js`: the whole script (metadata block and code). There are no dependencies.
- `okf/`: knowledge bundle. Start at [okf/index.md](okf/index.md).
- `README.md`: user-facing install and usage notes.
- `LICENSE`: MIT.

## Commands

There is no package.json, build, test suite, or linter. The only offline check is a syntax check.

Check (build, test and lint all map to this):

```sh
node --check stereo-to-mono.user.js && echo OK
```

Healthy output:

```text
OK
```

Manual test: install the script in Tampermonkey, Violentmonkey, or ScriptCat.
Open a page with stereo media, pick the menu command, and listen.

## Constraints

- Keep it one file with no dependencies and no build step.
- Bump `@version` in the metadata block for every behavior change. Managers update from `@updateURL`.
- Keep `@updateURL` and `@downloadURL` pointed at the raw `main` file of `chirag127/stereo-to-mono-userscript`.
- Use only the userscript manager menu to turn it on and off. Do not add floating buttons or panels to pages.
- It is off by default and saves no state.
- Keep the `GM_registerMenuCommand` grant as the only grant unless a feature needs more.
- A `MediaElementAudioSourceNode` can be made only once per element. Turning it off sets gain to 0 and keeps the graph.
- Iframe players (YouTube embeds, widgets) are out of scope.
- This is a public repo. Commit with the noreply identity. Before you push, scan for secrets and private paths.

## Knowledge

Read [okf/index.md](okf/index.md) for architecture, commands, and design decisions (OKF v0.3).
Update those notes in place when behavior changes.
