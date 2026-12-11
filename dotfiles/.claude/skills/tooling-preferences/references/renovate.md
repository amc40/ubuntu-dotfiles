# Renovate setup

How to make a `renovate.json5` carry out the preference in `SKILL.md`. Each
point below is something that went wrong, or nearly did, in the owner's repos.

## Automerge minor and patch, not majors or 0.x

```json5
{
  matchUpdateTypes: ["minor", "patch"],
  matchCurrentVersion: "!/^v?0\\./",
  automerge: true,
},
```

- Write the 1.0 floor as a regex. `matchCurrentVersion` is otherwise read with
  each dependency's own versioning, and some (GitHub Actions') cannot parse a
  range such as `>=1.0.0`, so the rule silently never matches them. A regex is
  tested against the locked or current version string whatever the versioning.
- Renovate merges only once every check on the PR passes, required or not, so
  CI is the gate. Turn on the repository's "Allow auto-merge" setting too, so
  GitHub merges as soon as CI passes instead of waiting for Renovate's next run.
- A group merges only if every update in it may. A 0.x package in an otherwise
  automerged group (a linter, say) holds the whole group back; if the group is
  dev tooling, where a bad update only fails CI, say so and ask the owner
  whether to let that group merge regardless.
- If merging to the default branch deploys, say so: automerge then means
  automatic deploys. Ask the owner before letting the deployed code's runtime
  dependencies merge themselves.

## Wait a week, and don't narrow the schedule

- `minimumReleaseAge: "7 days"` (14 for majors) with
  `internalChecksFilter: "strict"`, so a compromised or yanked release is
  likely caught before a PR exists. Let security fixes skip it:
  `vulnerabilityAlerts: { minimumReleaseAge: null, schedule: ["at any time"] }`
  and `osvVulnerabilityAlerts: true`.
- Give no `schedule` to ordinary updates. A schedule only says what a run may
  do; Mend decides when runs happen, hours apart, so a window of an hour or
  two can be missed every day and no PR ever opens. Where a schedule is needed
  (weekly lock file maintenance), make the window a whole day.
- Set `prHourlyLimit: 0`: the recommended preset's limit of 2 an hour silently
  postpones the rest, a security fix included.

## Lock files

- `lockFileMaintenance` refreshes what no manifest names, which a vulnerability
  audit of the whole lock file still checks. It runs the package manager's own
  upgrade, which `minimumReleaseAge` does not reach, so it takes releases
  minutes old.
- With uv, set `exclude-newer = "7 days"` under `[tool.uv]` so every lock waits
  a week; lock file maintenance can then automerge. A security fix under a week
  old then needs `exclude-newer-package = { <name> = false }` before it will
  lock; document that in the repo's `AGENTS.md`. Relock with a current uv after
  adding it.
- npm gained `min-release-age` in version 11. On an older npm, leave lock file
  maintenance for review.

## Moving off Dependabot

Delete `.github/dependabot.yml` in the same change, carry over what it covered
(ecosystems, groups, cooldowns), and close Dependabot's open PRs with a comment
pointing at Renovate. Deleting the file stops new PRs, not existing ones.
Renovate reads its config from the default branch, and opens a "Configure
Renovate" PR in a repo it can reach without one, so merge before adding the
repo to the app's installation.

## Check

Run `renovate-config-validator --strict renovate.json5` (from the `renovate`
npm package). The first real run's Dependency Dashboard issue shows what
Renovate found, what it is waiting on and any lookup it could not make.
