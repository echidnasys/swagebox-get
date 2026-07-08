# swagebox

**Shape your agents.**

A local-first, microVM-sandboxed agent development toolkit with a built-in
feedback loop that improves dev agents over time. The CLI is `swage`.

Project home: [swagebox.com](https://swagebox.com)

## Install

```sh
curl -fsSL https://swagebox.com/install | sh
```

The installer downloads the latest release bundle, verifies its sha256
against the release manifest, and runs the one privileged step
(`sudo swage setup`) that installs to `/usr/local/libexec/swage` and starts
the daemon. Re-running it refreshes an existing install.

**Requirements:** macOS 14+ on Apple silicon.

## Upgrade

```sh
swage upgrade
```

## What's in a release

| Asset | Purpose |
|-------|---------|
| `swage-<version>-darwin-arm64.tar.gz` | self-contained bundle: `swage` CLI, daemon, gateway, VM runner + dylibs |
| `swage-<version>-darwin-arm64.tar.gz.sha256` | bundle checksum |
| `latest.json` | release manifest consumed by the installer and `swage upgrade` |
| `install.sh` | the installer served at swagebox.com/install |

This repository hosts release assets only. Bundles include `libkrun`
(LGPL-2.1) and a patched `libkrunfw` (GPLv2); license and source details
ship with the release.
