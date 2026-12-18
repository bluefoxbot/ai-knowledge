---
tags: [package-json, npm-scripts, build, repochecker, prepack]
applies_to: "npm 11 and 12, js-controller >= 8.0"
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# npm scripts in ioBroker adapters: no prepare or install scripts, but prebuild and prepack are fine

`prebuild` and `prepack` are allowed in the `package.json` of an adapter. npm runs them only when someone builds or packs the adapter, not when it is installed (the npm documentation says otherwise for `prepack` and an installation from git; see below), and the repository checker does not report them.

The scripts that npm runs on an installation are not: the repository checker reports `install`, `postinstall`, `preprepare`, `prepare` and `postprepare` as errors (E0094), and `preinstall` with E0092, which it lists among the warnings. Why, and how the adapter is built instead, is in the entry "Keep build output out of git and set common.nogit, never use a prepare script".

## When npm runs which script

| Script | npm runs it | Repository checker |
| --- | --- | --- |
| `preinstall`, `install`, `postinstall` | on every installation of the package. npm 11 runs them for dependencies as well. npm 12 and later run them for a dependency only if the root `package.json` allows it in `allowScripts`; an adapter is a dependency of the ioBroker folder | `preinstall`: E0092 (listed among the warnings); `install`, `postinstall`: E0094 |
| `preprepare`, `prepare`, `postprepare` | on `npm install` without arguments in the project folder and on an installation from git. On `npm pack` and `npm publish` npm runs only `prepare` | E0094 |
| `prebuild` | before `npm run build` | not checked |
| `prepack` | on `npm pack` and `npm publish`, not on an installation from git (see below) | not checked |

A build needs the devDependencies (TypeScript, Vite), which a normal installation of the adapter does not install. With npm 11, a build in an install script runs on the user's system without them, so it usually fails. With npm 12, it does not run at all, unless the ioBroker folder allows it. dev-server allows install scripts only for js-controller and esbuild.

## Installation from git

The npm documentation says that `prepack` also runs "when installing a git dependency". pacote, the library npm uses for this, does not do that. In the cloned folder it first runs `npm install` with the devDependencies if the package has `workspaces` or a `build`, `prepack`, `prepare`, `preinstall`, `install` or `postinstall` script. That `npm install` runs `preprepare`, `prepare` and `postprepare` of the package. Then pacote runs `prepare` once more before it packs ("we *only* run prepare" in `dir.js`).

Own test with npm 11.6.2 and 12.2.3 (npm 12 with `--allow-git=all`, because it refuses git dependencies by default), packages installed with `npm install git+file://...`:

- `prepack`, `postpack`, `build`, `prepare` and `postinstall` scripts: `prepare` and `postinstall` ran, `prepack`, `postpack` and `build` never did.
- `preprepare`, `prepare`, `postprepare`, `prepack` and `postpack` scripts: the order was `preprepare`, `prepare`, `postprepare`, `prepare`. `npm pack` in the same package ran `prepack`, `prepare`, `postpack`.

So `prepack` itself never runs on an installation from git. It only makes pacote run `npm install` in the clone, which an adapter with a build step does anyway because of its `build` script. Besides, js-controller refuses an installation from GitHub if `io-package.json` has `common.nogit: true`; the check came with js-controller pull request #3120 and is in 8.0.0.

## Sources

- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M0000_PackageJson.js#L952-L970
- https://docs.npmjs.com/cli/v11/using-npm/scripts
- https://github.com/npm/cli/releases/tag/v12.0.0
- https://github.com/npm/pacote/blob/v21.0.3/lib/dir.js#L30-L50
- https://github.com/npm/pacote/blob/v21.0.3/lib/git.js#L152-L190
- https://github.com/ioBroker/dev-server/blob/c72c43620e2dce0fcbd396fa70239431373c2cc1/src/commands/Setup.ts#L159-L165
- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.0/packages/cli/src/lib/setup/adapterCompatibility.ts#L40-L46
- https://github.com/ioBroker/ioBroker.js-controller/pull/3120
