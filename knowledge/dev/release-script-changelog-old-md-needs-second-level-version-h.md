---
tags: [release-script, changelog, release, translations]
verified: 2026-12-17
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# release-script: CHANGELOG_OLD.md needs second-level version headings, and manual-review blocks non-interactive runs

## CHANGELOG_OLD.md

When the changelog is in `README.md` (entries `### x.y.z`) and `CHANGELOG_OLD.md` exists, `@alcalzone/release-script` keeps `numChangelogEntries` entries (default 5) in the README and moves the older ones to `CHANGELOG_OLD.md`, one level higher as `## x.y.z`. It also parses `CHANGELOG_OLD.md` with the prefix `##` only.

Many older adapters have a `CHANGELOG_OLD.md` written by hand with `### x.y.z`. These are not recognized as entries: the moved entry is inserted before the first `## ` entry of the file, wherever that is. In ioBroker.starline it landed between `### 0.0.2` and a lone `## 1.0.0` at the end of the file.

Before the release, convert the file to one level, newest first:

```md
# Older changes

## 1.1.0
* (author) ...

## 1.0.0
* (author) ...
```

## manual-review in a non-interactive shell

The plugin `manual-review` (recommended by the repository checker, S5026) asks "Are you done?" with a select prompt. `--yes` only answers yes/no prompts, not this one, so a release started by an agent or a script waits forever. The plugin cannot be switched off on the command line, only through the config file. A way that keeps the review:

```bash
# a copy of .releaseconfig.json without "manual-review"
npx release-script minor --yes --noPush -c /tmp/releaseconfig.json
git show --stat HEAD          # review the release commit
# corrections: edit, then
git commit --amend --no-edit && git tag -f -a v1.3.0 -m v1.3.0
git push && git push origin refs/tags/v1.3.0
```

Use `--dry` first to see the version bump; it does not show the changed files.

## Check the translated news

The plugin `iobroker` machine-translates the changelog into `common.news` of `io-package.json`. Admin shows these texts to the users, so read them in the release commit. In the 2.0.0 release of ioBroker.starline the translation turned "states" into countries (de "Staaten", zh-cn "各州"), `position.latitude` into `position.width` (pl), and dropped `>=` from the minimum versions (it).

## Sources

- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-changelog/src/index.ts#L134-L159
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-changelog/src/index.ts#L270-L280
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-manual-review/src/index.ts#L18-L24
- https://github.com/iobroker-community-adapters/ioBroker.starline/commit/9155347cf316d6a355b135f766cdbc0445690781
