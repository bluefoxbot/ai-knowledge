---
tags: [ci, github-actions, testing, unit-tests]
verified: 2026-12-17
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# ioBroker/testing-action-adapter runs only test:unit and test:integration, never npm test

## What the action runs

The job `adapter-tests` of `test-and-release.yml` uses `ioBroker/testing-action-adapter@v1`. After installing (and building with `build: true`) it runs exactly two test commands:

- **Run unit tests**: `if npm run | grep -q "test:unit"; then npm run test:unit; else echo "No unit tests defined, skipping..."; fi`
- **Run integration tests**: `npm run test:integration`

It never runs `npm test`. `npm run test:package` runs in the job `check-and-lint` (`ioBroker/testing-action-check`).

## Why it matters

Unit tests under another script name never run in CI, and the job is green anyway: the log only says "No unit tests defined, skipping...". Older adapters often have `test:js` or `test:ts` for their mocha tests, and `"test": "npm run test:js && npm run test:package"`. Locally `npm test` runs them, so nobody notices. In ioBroker.starline the unit tests ran as `test:js` for years and never ran in CI.

## Fix

Name the unit test script `test:unit`:

```json
"scripts": {
    "test:unit": "mocha \"test/unit/**/*.test.js\"",
    "test:package": "mocha test/package --exit",
    "test:integration": "mocha test/integration --exit",
    "test": "npm run test:unit && npm run test:package"
}
```

If the name must stay, set the inputs of the action instead: `unit-test-check-pattern` and `unit-test-command`, or `extra-tests` for an additional command before the built-in tests.

After the change, check the log of one adapter-tests job: it must say "Unit test script found" and show the mocha output.

## Sources

- https://github.com/ioBroker/testing-action-adapter/blob/afd89d4e3c4012b5c076365cda2491b006676d8b/action.yml#L30-L38
- https://github.com/ioBroker/testing-action-adapter/blob/afd89d4e3c4012b5c076365cda2491b006676d8b/action.yml#L92-L105
- https://github.com/iobroker-community-adapters/ioBroker.starline/pull/371
