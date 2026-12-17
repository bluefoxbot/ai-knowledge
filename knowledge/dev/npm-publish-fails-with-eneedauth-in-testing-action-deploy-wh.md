---
tags: [npm, trusted-publishing, deploy, github-actions, release]
verified: 2026-12-17
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# npm publish fails with ENEEDAUTH in testing-action-deploy when no matching trusted publisher exists

## Symptom

The job `deploy` of `test-and-release.yml` has `id-token: write` and no `npm-token`. The step "Publish package to npm" logs `using trusted publishing (OIDC) ...`, installs npm 11, prints the tarball contents and then fails:

```
npm error code ENEEDAUTH
npm error need auth This command requires you to be logged in to https://registry.npmjs.org/
npm error need auth You need to authorize this machine using `npm adduser`
```

The OIDC token was there: without it the action warns "No npm-token provided and no OIDC token available". npm exchanges the token for a publish token only when npmjs.com has a trusted publisher for the package that matches the run. Otherwise npm goes on without authentication and stops with `ENEEDAUTH`. The reason is only in npm's debug log on the runner, which the action does not upload. Because the publish failed, the action creates no GitHub release either.

## Where it comes from

The template update "Update from template: X0000-MigrateToTrustedPublishing" (October 2025) commented out `npm-token` in the workflows of many adapters. If no owner added the trusted publisher on npmjs.com, the first release after that update fails this way. With ioBroker.starline 2.0.0, both a missing publisher and a first entry that did not match ended in `ENEEDAUTH`, not in the `404` that the ioBroker guide describes for typos. After the entry was corrected, the publish went through with provenance.

## Fix

An npm owner of the package adds the publisher on npmjs.com (package, Settings, Trusted Publisher, GitHub Actions), as the ioBroker guide describes:

- Organization or user: the GitHub owner, e.g. `iobroker-community-adapters`
- Repository: the name exactly as on GitHub, e.g. `ioBroker.starline`
- Workflow filename: `test-and-release.yml`, without `.github/workflows/`
- Environment name: empty
- Allowed actions: "Allow npm publish" checked

No new version or tag is needed. Re-run only the failed jobs of the tag's run:

```bash
gh run rerun <run-id> --failed
```

The re-run uses the same tag and commit; test jobs that already passed are not repeated. Check the result with `npm view <package> version` and `gh release view v<version>`. The registry may need a minute before `latest` shows the new version.

## Sources

- https://github.com/ioBroker/testing-action-deploy/blob/9493f83822b09557b54ac103bf214c1fb0f91e61/action.yml#L113-L131
- https://docs.npmjs.com/trusted-publishers
- https://github.com/ioBroker/ioBroker.docs/blob/master/docs/de/dev/adapternpm.md
- https://github.com/iobroker-community-adapters/ioBroker.starline/actions/runs/50115599037
