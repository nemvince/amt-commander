# AMT Commander _(amt-commander)_

<img src="./apps/site/public/mesh256.png" align="right" alt="MeshCommander logo" width="256" height="256">

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)

Web-based Intel AMT console: hardware KVM, serial-over-LAN and IDE-R in the browser.

A from-scratch rewrite of MeshCommander as a TypeScript/Preact application,
trying to fit into the original size constraints while keeping as many features
as possible.

## Table of Contents

- [Background](#background)
- [Install](#install)
- [Usage](#usage)
- [Building a custom console](#building-a-custom-console)
- [Screenshots](#screenshots)
- [Tested on](#tested-on)
- [Maintainers](#maintainers)
- [Thanks](#thanks)
- [Contributing](#contributing)
- [License](#license)

## Background

MeshCommander is an Intel(R) Active Management Technology (Intel(R) AMT) remote
management tool: a hardware-KVM remote desktop viewer, a Serial-over-LAN
terminal, IDE-Redirection and much more. It is deliberately space efficient so
that it can be uploaded into Intel AMT flash space and served by the device's
own web server.

The original [MeshCommander](https://github.com/Ylianst/MeshCommander) is
developed by [Ylian Saint-Hilaire](https://github.com/Ylianst), a million thanks
to him for the original source code.

| Path | What it is |
| --- | --- |
| `apps/console` | The console itself. One Vite build per feature selection, inlined and zopfli-compressed into a single `.htm.gz` small enough for AMT user flash. |
| `apps/site` | The promo site: screenshots, a feature picker with live measured sizes, a theme gallery, a replayed live demo, and the exact CLI command that builds and flashes your selection. It never builds a *custom* artifact — the only thing it compiles is its own demo console, at build time. |
| `packages/build-system` | The feature manifest, the theme registry, the size estimator, the AMT loader and the CLI/TUI picker that builds and flashes. The only thing in the repository that produces an artifact. |
| `packages/mock` | A mock AMT device for development: real captured WSMAN responses, a canned redirection session, and the export that the site's demo replays. |

## Install

Everything is a Bun workspace; `bun install` once at the root is all the setup
there is.

```sh
bun install
```

## Usage

```sh
bun run build        # every workspace (default console selection)
                     # plus the promo site, including its demo console
bun run typecheck    # tsc -b across the workspace
bun run console      # the console dev server (proxies /wsman to mock)
bun run mock         # the mock AMT device on :8765
bun run site         # the promo site dev server
```

Development runs against `packages/mock`, so no AMT hardware is needed to work
on the console.

## Building a custom console

Building a custom console — pick features, see what they cost, build it, flash
it — is one command, and it is the same command the promo site hands you:

```sh
bun run cli # interactive picker
bun run cli build --features Desktop,Terminal,IDER --theme midnight
bun run cli install --host 10.0.0.1 -u admin -p secret --name small
```

Sizes shown by the picker are measurements, never guesses: `bun run cli measure`
runs real builds and records them in `apps/console/build/.size-cache.json`.

The full walkthrough, from first build to flashing a device, is in
[docs/building.md](docs/building.md).

The screenshots on the site and the demo console inside it are generated the
same way and committed: `bun run --cwd apps/site shots` re-captures the shots
against the mock device, and `bun run --cwd apps/site build` rebuilds the demo.
Both are worth re-running after a change to the console's chrome.

## Screenshots

![KVM page](./apps/site/public/shots/dark/kvm.png)
![Hardware page](./apps/site/public/shots/dark/hardware.png)

## Tested on

| Device | State |
| --- | --- |
| HP EliteDesk 800 G2 Mini | Works fully |

## Maintainers

- Tamás Vince ([@nemvince](https://github.com/nemvince))

## Thanks

- [Ylian Saint-Hilaire](https://github.com/Ylianst) for the original
  MeshCommander, which this rewrite follows feature by feature.

## Contributing

Questions and bug reports go to the [issue
tracker](https://github.com/nemvince/amt-commander/issues). Pull requests are
welcome — run `bun run typecheck` before opening one, and check the size budget
with `bun run cli measure` when touching the console.

## License

Apache-2.0 — see the `license` file in this repository. The original
MeshCommander is by Ylian Saint-Hilaire; this rewrite is © Tamás Vince.
