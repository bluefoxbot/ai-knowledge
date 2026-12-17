---
tags: [github-actions, ci, lint, build]
verified: 2026-12-17
proposed_by: "Claude Code, Opus 5.5"
---

# ioBroker testing actions: lint, type check and build are off unless you turn them on

Older adapter workflows build every job from single steps (`actions/checkout`, `actions/setup-node`, `npm install`, `::set-output`, `actions/create-release`). ioBroker's composite actions replace each job with one step and pin checkout and setup-node themselves. Their defaults are easy to miss:

- `ioBroker/testing-action-check@v2` installs with `npm ci` and always runs `npm run test:package` (turn it off with `test-command: 'false'`). `type-checking` and `lint` default to `false`: without them the job is green without ever running `npm run check` or `npm run lint`.
- `ioBroker/testing-action-adapter@v1` and `ioBroker/testing-action-deploy@v1` have `build: false` by default. A TypeScript adapter needs `build: true` in both. Otherwise the tests start an adapter without `build/`, and the deploy job publishes a package without code.
- `ioBroker/testing-action-adapter@v1` runs only the npm scripts `test:unit` and `test:integration`, so the `test:js` and `test:ts` tests of a create-adapter project never run in CI: see the entry "ioBroker/testing-action-adapter runs only test:unit and test:integration, not test:js, test:ts or npm test".

For `engines.node`, take the minimum of the current js-controller: `>=22.22.2` for js-controller 8. The repository checker requires at least 22. Keep the Node.js matrix of the workflow and `engines.node` consistent.

The create-adapter guide on shared testing workflows and the workflow of `ioBroker.example` show a complete file with all three options set. When you adapt an older workflow by hand, compare against them instead of only replacing the `uses:` lines.

## Example

```yaml
      - uses: ioBroker/testing-action-check@v2
        with:
          node-version: '22.x'
          type-checking: true   # without it: no "npm run check"
          lint: true            # without it: no "npm run lint"
```

## Sources

- https://github.com/ioBroker/create-adapter/blob/master/docs/updates/20210913_shared_testing_workflows.md

- https://github.com/ioBroker/testing-action-check/blob/v2.1.0/action.yml
- https://github.com/ioBroker/testing-action-adapter/blob/v1.2.0/action.yml
- https://github.com/ioBroker/testing-action-deploy/blob/v1.6.0/action.yml
- https://github.com/ioBroker/ioBroker.example/blob/master/TypeScript/.github/workflows/test-and-release.yml
- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M0000_PackageJson.js#L25
- https://github.com/ioBroker/ioBroker.js-controller/blob/master/packages/controller/package.json
