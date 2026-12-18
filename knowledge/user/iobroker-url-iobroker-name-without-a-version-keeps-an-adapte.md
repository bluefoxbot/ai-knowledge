---
tags: [cli, npm, install, tarball]
applies_to: "tested with npm 10.9.8 and 11.6.2"
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# `iobroker url iobroker.<name>` without a version keeps an adapter installed from a tarball

## Symptom

An adapter was installed from a tarball, for example `iobroker url /home/pi/iobroker.example-1.2.3.tgz`. Later `iobroker url iobroker.example` reports a successful installation, but the instance still runs the files from the tarball. If the tarball had no `build/`, the log keeps showing `startInstance example.0: cannot find start file!`.

## Why

`iobroker url iobroker.example` runs `npm install iobroker.example` in the ioBroker folder. After the installation from the tarball, the `package.json` there contains `"iobroker.example": "file:.../iobroker.example-1.2.3.tgz"`. For a package name without a version or tag, npm keeps the entry that is already there, answers "up to date" and installs nothing.

js-controller looks for the start file in this order: `common.main` from `io-package.json`, `main` from `package.json`, `main.js`, `<name>.js`. If none of them exists, the instance does not start.

## Fix

Give a tag or a version after the package name. npm then replaces the `file:` entry with the version from the registry:

```bash
iobroker url iobroker.example@latest
```

Instead of `latest`, an exact version number works as well. Afterwards the `package.json` of the ioBroker folder contains `"iobroker.example": "^1.2.3"` again, and later upgrades come from npm as usual.

## Sources

- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/cli/src/lib/setup/setupInstall.ts#L1880-L1999
- https://github.com/npm/cli/blob/v11.6.2/workspaces/arborist/lib/arborist/build-ideal-tree.js#L533
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/common-db/src/lib/common/tools.ts#L3566-L3602
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/controller/src/lib/controller/instances/instanceStarter.ts#L308
- https://github.com/iobroker-community-adapters/ioBroker.chromecast/issues/614
