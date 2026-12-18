---
tags: [package-json, npm-scripts, build, repochecker, prepack]
applies_to: "npm 11 and 12, js-controller >= 8.0"
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# npm scripts in ioBroker adapters: no prepare or install scripts, but prebuild and prepack are fine

`prebuild` and `prepack` are allowed in the `package.json` of an adapter. npm runs them only when someone builds or packs the adapter, not when it is installed, and the repository checker does not report them.

The scripts that npm runs on an installation are not allowed: `preinstall`, `install`, `postinstall`, `preprepare`, `prepare`, `postprepare`. Why, and how the adapter is built instead, is in the entry "Keep build output out of git and set common.nogit, never use a prepare script".

## When npm runs which script

| Script | npm runs it | Repository checker |
| --- | --- | --- |
| `preinstall`, `install`, `postinstall` | on every installation of the package. npm 11 runs them for dependencies as well. npm 12 and later run them for a dependency only if the root `package.json` allows it in `allowScripts`; an adapter is a dependency of the ioBroker folder | `preinstall`: E0092 (listed among the warnings); `install`, `postinstall`: E0094 |
| `preprepare`, `prepare`, `postprepare` | on `npm install` without arguments in the project folder, on `npm pack` and `npm publish`, and on an installation from git | E0094 |
| `prebuild` | before `npm run build` | not checked |
| `prepack` | on `npm pack` and `npm publish`, not on an installation from git (see below) | not checked |

A build needs the devDependencies (TypeScript, Vite), which a normal installation of the adapter does not install. With npm 11, a build in an install script fails on the user's system. With npm 12, it does not run at all, unless the ioBroker folder allows it. dev-server allows install scripts only for js-controller and esbuild.

## Installation from git

The npm documentation says that `prepack` also runs "when installing a git dependency". pacote, the library npm uses for this, does not do that. In the cloned folder it first runs `npm install` with the devDependencies if the package has a `build`, `prepack`, `prepare`, `preinstall`, `install` or `postinstall` script. Then it runs only `prepare` before it packs ("we *only* run prepare" in `dir.js`).

Tested with npm 11.6.2 and 12.2.3 (npm 12 with `--allow-git=all`, because it refuses git dependencies by default): a package with `prepack`, `postpack`, `build`, `prepare` and `postinstall` scripts was installed with `npm install git+file://...`. `prepare` and `postinstall` ran, `prepack`, `postpack` and `build` never did.

So `prepack` changes nothing for an installation from git. js-controller 8.0 and later refuse an installation from GitHub anyway if `io-package.json` has `common.nogit: true`.

## Use prepack so that npm pack works in a git checkout

`npm pack` in a fresh git checkout of an adapter with a build step creates a tarball without `build/`, because the build output is not in git and no script builds it. Example: ioBroker.chromecast 4.3.0 has `build` in `.gitignore` and `"main": "build/main.js"`. `npm pack` in a fresh checkout of the tag packs 75 files and none below `build/`; the package on npm has 103 files, including `build/main.js`. Installed with `iobroker url <file>.tgz`, the instance does not start, and js-controller logs `startInstance chromecast.0: cannot find start file!` (issue #614).

A `prepack` script builds before packing:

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
- https://github.com/npm/cli/releases/tag/v12.0.0
- https://github.com/npm/pacote/blob/v21.0.3/lib/dir.js#L30-L50
- https://github.com/npm/pacote/blob/v21.0.3/lib/git.js#L152-L190
- https://github.com/ioBroker/dev-server/blob/c72c43620e2dce0fcbd396fa70239431373c2cc1/src/commands/Setup.ts#L159-L165
- https://github.com/ioBroker/ioBroker.js-controller/blob/5476660e460b204a21e0f1007aeecaa7a5af92ae/packages/cli/src/lib/setup/adapterCompatibility.ts#L35-L46
- https://github.com/iobroker-community-adapters/ioBroker.chromecast/blob/v4.3.0/.gitignore
- https://github.com/iobroker-community-adapters/ioBroker.chromecast/issues/614
