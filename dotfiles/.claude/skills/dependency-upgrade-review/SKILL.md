---
name: dependency-upgrade-review
description: Check dependency updates that wait for a person (majors, and 0.x minors) before they merge - whether anything breaks for this repo, and what is new that it could use - and report on each pull request. Use when asked to review, vet or summarise pending major version or dependency-update PRs from Renovate or Dependabot, or to decide whether an upgrade is safe. Not for choosing the update tool or its automerge policy (use tooling-preferences).
---

# Reviewing dependency upgrades

An update that waits for review waits because it may break something. The
review answers two questions for this repository, not in general: does
anything it relies on change, and is anything new worth using? It ends in a
comment on the pull request that the owner can act on without re-reading the
changelog.

## Find what is waiting

List the open update PRs that will not merge themselves. For each, note its CI
status and any comment the update bot left. When several are waiting, review
independent upgrades in parallel, one subagent each, and give each the repo
path, the versions and this workflow.

## Coupled upgrades

An update that fails to lock (Renovate's "Artifact update problem" comment, a
failing lockfile check, a pyproject or package.json change with no lockfile
change) usually needs another dependency to move with it: one package's new
major requires the other's. Confirm from the resolver's error, review the pair
as one upgrade, and say on both PRs that they must land together. Suggest a
grouping rule (`groupName` on both packages) so the bot opens one PR next time.

## For each upgrade

1. **Map the usage.** Every import and call site in source and tests, in every
   package of the repo, and what the code uses it for.
2. **Read the primary sources** for every version between the current and the
   target: the changelog, release notes and migration guide. Breaking changes
   often sit in a minor's notes ("removed deprecated ...") rather than the
   major's.
3. **Run it.** In a scratch copy, never the checkout, apply the target version,
   lock, and run the repo's one command for every gate (the `repo-scaffolding`
   skill describes it). Green CI on the PR is not enough when tests do not
   cover a usage the changelog touches; name those gaps.
4. **Judge each breaking change** against the usage: affects this repo (with
   file:line and the change needed), or does not (and why not).
5. **Pick out new functionality** that fits how this repo works. Leave out
   anything generic; one line each on what it would replace or enable here.

## The comment

Post one comment per PR, starting with the verdict:

- **Safe to merge**, **Needs changes** (list them, file:line) or **Blocked**
  (say on what, such as a coupled upgrade).
- Breaking changes that affect this repo, then ones checked and found not to.
- What was verified by running, and what rests on the docs alone.
- Useful new functionality, if any.
- The sources read, linked.

Keep it short enough to read in a minute. Do not merge, close or push fixes to
the PR unless asked; offer them instead.
