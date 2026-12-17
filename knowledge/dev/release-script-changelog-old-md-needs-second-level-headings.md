---
tags: [release-script, changelog, changelog-old, readme]
applies_to: "@alcalzone/release-script 5.2 (tested with 5.2.1)"
verified: 2026-12-17
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# release-script: CHANGELOG_OLD.md needs second-level headings

When the changelog is in `README.md` (there is no `CHANGELOG.md`) and a `CHANGELOG_OLD.md` exists, `@alcalzone/release-script` keeps the newest entries in the README and moves the older ones to `CHANGELOG_OLD.md`. How many stay is set by `numChangelogEntries` (`-n`, default 5).

In the README the entries are `### x.y.z`. In `CHANGELOG_OLD.md` the script writes them one level higher, as `## x.y.z`. It also reads `CHANGELOG_OLD.md` with the prefix `##` only: a line `### x.y.z` is not an entry there.

Many older adapters have a `CHANGELOG_OLD.md` written by hand with `### x.y.z`. The script sees no entries in it and inserts the moved entries in front of the first `## x.y.z` heading of the file, or at the end of the file if there is none. They land wherever that first `## x.y.z` stands, in a file written by hand usually below the oldest version, and the file mixes both levels.

Example: before the 2.0.0 release of ioBroker.starline, its `CHANGELOG_OLD.md` had `### 0.2.0` to `### 0.0.2` and a lone `## 1.0.0` at the end. Run on these files, release-script 5.2.1 puts `## 1.1.0` from the README between `### 0.0.2` and `## 1.0.0`. The release commit shows the file after it was fixed by hand.

A dry run does not show this: `--dry` only prints "Dry run, would update changelog". Look at `CHANGELOG_OLD.md` in the review before the release commit, or fix the file first.

## Fix

Before the release, change every version heading in `CHANGELOG_OLD.md` to `## `, newest first. The text before the first version heading, e.g. the title, stays as it is.

```md
# Older changes

## 1.1.0
* (author) ...

## 1.0.0
* (author) ...
```

## Sources

- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-changelog/src/index.ts#L103-L117
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-changelog/src/index.ts#L134-L160
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-changelog/src/index.ts#L41-L90
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-changelog/src/index.ts#L269-L292
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-changelog/src/index.ts#L326-L333
- https://github.com/iobroker-community-adapters/ioBroker.starline/blob/5b50bcd580e508d7c151d552f5b0746e3d780af3/CHANGELOG_OLD.md
- https://github.com/iobroker-community-adapters/ioBroker.starline/commit/9155347cf316d6a355b135f766cdbc0445690781
