---
tags: [cli, npm, install, tarball]
applies_to: "npm 10.9.8 to 12.2.3"
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# `iobroker url iobroker.<name>` without a version keeps an adapter installed from a tarball

## Symptom

An adapter was installed from a tarball, for example `iobroker url /home/pi/iobroker.example-1.2.3.tgz`. Later `iobroker url iobroker.example` reports a successful installation, but the instance still runs the files from the tarball. If the tarball has no start file, for example because it was packed in a git checkout without `build/`, the log keeps showing `startInstance example.0: cannot find start file!`. ioBroker.chromecast issue #614 is such a case.

## Why

`iobroker url` runs npm in the root folder of the ioBroker installation, usually `/opt/iobroker`, and npm saves the package in the `package.json` there. After the installation from the tarball it contains a `file:` entry with the path relative to that folder, e.g. `"iobroker.example": "file:../../home/pi/iobroker.example-1.2.3.tgz"`.

`iobroker url iobroker.example` runs `npm install iobroker.example`. For a package name without a version or tag, npm keeps the entry that is in `package.json`, answers "up to date" and changes nothing. npm succeeds, so js-controller reports the installation as done.

js-controller looks for the start file in this order: `common.main` from `io-package.json`, `main` from `package.json`, `main.js`, `<name>.js`. If none of them exists, the instance does not start.

## Fix

Give a tag or a version after the package name. npm then installs the package from the registry and replaces the `file:` entry:

```bash
iobroker url iobroker.example@latest
```

An exact version works as well, also the version of the tarball: npm replaces the files if they differ from the package on npm. For a version, js-controller adds `--save-exact`, so `package.json` then holds `"1.2.3"`. For `@latest`, npm writes `"^1.2.3"`.

If the adapter is in the repository of the host, `iobroker upgrade example@<version>` works too. With a version, js-controller installs `iobroker.example@<version>` from npm, also when that version is installed already. Without a version, `iobroker upgrade example` helps only if the repository has a newer version than the tarball; otherwise it answers "is up to date" and keeps the tarball. The same happens with a tag such as `@latest` that names the installed version.

## Tested

With npm 10.9.8, 11.6.2, 11.21.3 and 12.2.3: a package was installed from a tarball without its main file. `npm install <name>` answered "up to date" and kept the `file:` entry and the incomplete files. `npm install <name>@latest` and `npm install --save-exact <name>@<version of the tarball>` installed the complete package from the registry.

## Sources

- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/cli/src/lib/setup/setupInstall.ts#L1880-L1999
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/common-db/src/lib/common/tools.ts#L1724-L1790
- https://github.com/AlCalzone/pak/blob/v0.12.0/src/lib/package-managers/npm/index.ts#L178-L210
- https://github.com/npm/cli/blob/v11.6.2/workspaces/arborist/lib/arborist/build-ideal-tree.js#L533-L550
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/common-db/src/lib/common/tools.ts#L3566-L3602
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/controller/src/lib/controller/instances/instanceStarter.ts#L304-L310
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/cli/src/lib/setup/setupUpgrade.ts#L335-L428
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/cli/src/lib/setup/setupUpgrade.ts#L579-L631
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/cli/src/lib/setup/setupInstall.ts#L191-L244
- https://github.com/iobroker-community-adapters/ioBroker.chromecast/issues/614#issuecomment-7841214767
