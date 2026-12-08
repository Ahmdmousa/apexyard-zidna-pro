# PR Workflow — Branch refresh and carry-over

Read this when a PR is behind its base branch, or after a base-branch refresh. The hard stops are in [`.claude/rules/pr-workflow.md`](../../../.claude/rules/pr-workflow.md).

## The PR must be up to date with its base branch (me2resh/apexyard#1386)

A merge queue creates a race. PR A merges to the base branch first. PR B's last
CI run still reflects the old base. `/approve-merge` checks whether the PR is
behind its base before it merges. The check reads the compare API's
`behind_by` field, not the forge's `mergeStateStatus` field. GitHub only
reports `mergeStateStatus=BEHIND` under a strict ruleset policy. This repo's
own `dev` ruleset does not set that policy. A PR behind an unprotected base
would otherwise report `BLOCKED`, `CLEAN`, or `UNKNOWN`, and the check would
never fire. The config key `merge.require_up_to_date` (default `true`, in
`.claude/project-config.defaults.json` under `merge`) controls this check.
When the check is on and the PR is behind, the skill stops before the merge.
It does not merge on a CI result computed against a stale base. A failed
compare-API call also stops the merge. The skill never treats a failed check
as evidence the PR is up to date.

After each integration-branch push, the workflow refreshes only the oldest eligible behind PR with the `ready-to-merge` label.
Eligible PRs are open, non-draft, and from the same repository.
A failed attempt stops the refresh run.
Rex adds the label on APPROVED and removes it on CHANGES REQUESTED.
A new non-merge commit removes the label and needs another Rex review.
Base-branch merge commits retain the label. Carry-over keeps Rex's approval only when the existing check returns `true`.
A refresh failure comment means the orchestrator must resolve the conflict or API failure.

Fork PRs are the exception. The workflow skips a PR whose head repository differs from the base repository.
A fork PR does not refresh automatically, and a new commit on it does not remove its label.
For a fork PR, compare the Rex marker SHA with the PR head to see what was reviewed.
Update a fork PR branch only after the user approves, because the branch belongs to the contributor.

When the skill stops on a same-repository PR, wait for the automatic refresh and green CI.
Run the carry-over check before requesting another Rex round.
Request a delta re-review when the check does not return `true`.
Then run `/approve-merge <pr>` again with the required per-PR human approval.
For unlabelled PRs, obtain user approval before a manual branch update.

## Carry-over check after a refresh (me2resh/apexyard#1638)

A base-branch refresh changes the HEAD SHA, so the Rex marker names the old
SHA. The merge gate can carry that marker over to the new HEAD (AgDR-0178,
me2resh/apexyard#1437 and #1456). Do not spend a Rex round on a refresh that
the gate accepts.

Run this command from a clone of the PR's repository:

```bash
bash -c '. "$1/.claude/hooks/_lib-merge-behind.sh" && rex_approval_carries_over "$2" "$3" "$4" "$5"' \
  _ <ops-root> <owner/repo> <rex-approved-sha> <new-head-sha> <base-branch>
```

`<ops-root>` is the root of the ops fork. `<rex-approved-sha>` is the SHA in
the Rex marker. `<new-head-sha>` is the PR head after the refresh.

- `true`: do not spawn Rex. The merge gate and `/approve-merge` step 4 run
  the same check and accept the existing Rex marker.
- `false` or `unknown`: ask for a short Rex delta re-review of the new merge
  commit. The gate refuses the existing marker in both cases.

The check returns `true` only when all of these conditions are true:

- The first-parent chain reaches the marker SHA within 10 merge steps.
- The forge reports exactly two parents for each step.
- Each second parent is an ancestor of the base branch tip. The tip comes
  from the forge branches endpoint, so a tag cannot replace the branch name.
- An isolated `git merge-tree --write-tree` of each step's parents gives
  the tree that the forge reports for that step.

Both the Rex marker and the CEO marker use this rule through the same function.
Each chain must reach the SHA in the marker being checked.
Any failed check returns `false` or `unknown` and prevents carry-over.

The merge-tree step runs in an empty `GIT_DIR` that reads objects only
through alternates. A local merge driver or grafts entry cannot change its
result.

A merge commit with a hand-resolved conflict fails the tree comparison. A
merge commit with a hunk that git's own merge did not produce also fails it.
Two existing tests prove the refusal:

- `test_lib_merge_behind.sh` case 12: the check returns `false` for a
  hand-resolved conflict merge.
- `test_block_unreviewed_merge.sh` CO4: the merge gate still blocks that
  merge.

A rebase or a force-push does not qualify. Ask for a Rex delta re-review.
Repeated clean base merges qualify only when every step passes the checks above.
A chain longer than 10 steps requires new Rex and CEO approvals.

This check adds no new blocking condition to `block-unreviewed-merge.sh`. The
gate's marker and SHA checks stay unchanged. The stop happens inside
`/approve-merge`, before the merge command runs.

## CEO approval across a verified merge chain

The "one authorization moment" rule (explicit per-PR approval; `/approve-merge` writes the CEO marker and merges in one turn) is in the core file, [`.claude/rules/pr-workflow.md`](../../../.claude/rules/pr-workflow.md) § "Plan-level "go" is NOT merge approval".

**CEO-decided exception to "one authorization moment" (AgDR-0178, amended by [AgDR-0232](../../../docs/agdr/AgDR-0232-carry-approvals-across-base-merge-chains.md)).**
The CEO extended this rule on 2026-10-12.
`rex_approval_carries_over` verifies a chain of up to 10 clean base merges.
Both Rex and CEO markers use this function with their own marker SHA.
Each step must pass the forge two-parent, base ancestry, and isolated tree checks above.
A valid chain preserves the original per-PR owner approval at the new HEAD.
No fresh `/approve-merge` invocation is needed for that verified chain.
The original approval must still explicitly name the PR.
Any case the function cannot fully verify requires a fresh `/approve-merge` invocation.

---

*Part of [ApexYard](https://github.com/me2resh/apexyard) — multi-project SDLC framework for Claude Code · MIT.*
