---
tags: [package-json, npm-scripts, build, repochecker, prepack]
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# npm scripts in ioBroker adapters: no prepare or install scripts, but prebuild and prepack are fine

## Rule

An ioBroker adapter has none of these scripts in `package.json`:

- `preinstall`, `install`, `postinstall`
- `preprepare`, `prepare`, `postprepare`

`prebuild` and `prepack` are allowed: npm runs them only when someone builds or packs the adapter, never when it is installed.

The adapter is built before it is published: locally with `npm run build`, in CI with `build: true` in `ioBroker/testing-action-adapter` and `ioBroker/testing-action-deploy`. The npm package already contains the build output (see "Keep build output out of git and set common.nogit, never use a prepare script").

## When npm runs which script

| Script | npm runs it | Repository checker |
| --- | --- | --- |
| `preinstall`, `install`, `postinstall` | on every installation of the package, so on the system of every user when js-controller installs or upgrades the adapter | `preinstall`: E0092 (listed among the warnings); `install`, `postinstall`: E0094 |
| `preprepare`, `prepare`, `postprepare` | on `npm install` without arguments in the project folder, on `npm pack` and `npm publish`, and on an installation from git | E0094 |
| `prebuild` | before `npm run build` | not checked |
| `prepack` | on `npm pack` and `npm publish` | not checked |

A build needs the devDependencies (TypeScript, Vite), which a normal installation of the adapter does not install. A build in an install script therefore fails on the user's system or makes the installation slow. npm 12 no longer runs the install scripts of dependencies by default, and an adapter is a dependency of the ioBroker installation, so its install script would not run at all; dev-server allows install scripts explicitly, and only for js-controller and esbuild.

An installation from git (pacote) runs only `prepare`, not `prepack`. Before that, it runs `npm install` with the devDependencies in the cloned folder if the package has a `build`, `prepack`, `prepare` or install script. An adapter with a build step has a `build` script anyway, so `prepack` changes nothing there, and with `common.nogit: true` js-controller refuses an installation from GitHub.

## Use prepack so that npm pack works in a git checkout

`npm pack` in a fresh git checkout of an adapter with a build step creates a tarball without `build/`, because the build output is not in git and no script builds it. Installed with `iobroker url <file>.tgz`, the instance does not start, and js-controller logs `startInstance <name>.0: cannot find start file!`. A `prepack` script builds before packing:

```json
"scripts": {
    "build:ts": "tsc -p tsconfig.build.json",
    "prepack": "npm run build:ts"
}
```

Let `prepack` build only what is not committed, for example the TypeScript output when the built admin UI is committed. `npm pack` then needs the devDependencies, so run `npm ci` first. In CI, `testing-action-deploy` builds with `build: true`, and `npm publish` runs `prepack` once more, which costs only the time of that build.

## Sources

- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M0000_PackageJson.js#L952-L970
- https://docs.npmjs.com/cli/v11/using-npm/scripts
- https://github.com/npm/pacote/blob/v21.0.3/lib/dir.js#L30-L50
- https://github.com/npm/pacote/blob/v21.0.3/lib/git.js#L152-L190
- https://github.com/ioBroker/dev-server/blob/c72c43620e2dce0fcbd396fa70239431373c2cc1/src/commands/Setup.ts#L159-L165
- https://github.com/iobroker-community-adapters/ioBroker.chromecast/issues/614
