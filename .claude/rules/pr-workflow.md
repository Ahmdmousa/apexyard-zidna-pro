# PR Workflow — Hard Stops

This file holds the rules most pushes and merges need. The mechanics behind them are in three companion files. Read one only when its trigger applies:

| File | Read it when |
|---|---|
| [`docs/rules/pr-workflow/ci.md`](../../docs/rules/pr-workflow/ci.md) | You need the framework CI tiers, the CI wait order, or prompt cache lifetime, or you push hook or shell changes that CI cannot cover (`/bin/bash` 3.2, macOS awk) |
| [`docs/rules/pr-workflow/branch-refresh.md`](../../docs/rules/pr-workflow/branch-refresh.md) | A PR is behind its base, or a base-branch refresh changed its HEAD |
| [`docs/rules/pr-workflow/merge-gates.md`](../../docs/rules/pr-workflow/merge-gates.md) | A merge gate refuses, or you handle review markers |

## Before `git push` (HARD STOP)

**Never** push without running CI checks locally. This prevents wasted CI minutes and failed checks.

```
[ ] Lint passes?              NO → fix before pushing
[ ] Type check passes?        NO → fix before pushing
[ ] Tests pass?               NO → fix before pushing
[ ] Build succeeds?           NO → fix before pushing
[ ] Only intended files staged?  NO → use specific `git add <file>` (NEVER `git add -A`)
[ ] PR title matches format?     NO → type(TICKET-ID): description
```

A common pattern is `npm run lint && npm run typecheck && npm run test && npm run build`. Add the framework's own validator where one applies, for example `sam validate --lint`, `terraform validate` or `cdk synth`.

In an ApexYard fork, the `.githooks/pre-push` git-native hook enforces this once installed (`git config core.hooksPath .githooks`). The `pre-push-gate.sh` Claude Code hook only reminds you to install it, and only when it is missing. See AgDR-0173.

CI does not run `/bin/bash` 3.2 or macOS system awk. Run
`/bin/bash bin/run-hook-tests.sh` locally before you push. See [AgDR-0236](../../docs/agdr/AgDR-0236-tiered-ci.md) and [AgDR-0259](../../docs/agdr/AgDR-0259-no-macos-ci-runners.md).

## Before `gh pr create`

```
[ ] Ticket exists?            NO → create the ticket FIRST
[ ] Ticket has AC?            NO → add acceptance criteria
[ ] Branch has ticket ID?     NO → rename branch
[ ] PR title has ticket ID?   NO → fix format (single ticket per title)
```

## After `gh pr create`

```
[ ] Wait for green CI with a Monitor (the orchestrator waits, never a reviewer)
[ ] Invoke Code Reviewer agent
[ ] Wait for Code Reviewer approval
[ ] Wait for human approver (explicit "approved" or similar)
```

A review agent runs `gh pr checks` once and reports what it saw. It never waits for CI. `block-reviewer-ci-wait.sh` enforces this. See [`docs/rules/pr-workflow/ci.md`](../../docs/rules/pr-workflow/ci.md).

## Before `gh pr merge` (HARD STOP)

### Least privilege is mandatory

Agents must use the normal, least-privileged workflow. They must not use administrator flags, `sudo`, force pushes, `--no-verify`, role-assumption commands, privileged API alternatives, or any other bypass to overcome a blocked check. If the normal path is unavailable, stop and report the missing requirement. An operator may perform exceptional privileged work directly outside the agent workflow; the agent must not do it on the operator's behalf.

```
[ ] Code Reviewer approved for THIS commit SHA?     NO → WAIT
[ ] Human approver approved THIS specific PR?       NO → WAIT, ASK EXPLICITLY
[ ] PR up to date with its base branch?             NO → STOP, see docs/rules/pr-workflow/branch-refresh.md
```

NO EXCEPTIONS. Not for "small fixes". Not for "just a typo".

- **Up to date with base.** `/approve-merge` stops when the PR is behind its base branch (`merge.require_up_to_date`, default `true`). After a base-branch refresh, run the carry-over check before you ask for another Rex round.
- **Both merge shapes are gated.** The gates fire on `gh pr merge` and on `gh api .../pulls/<N>/merge`. Using `gh api` to get around a gate is a rule violation. If a gate misfires, fix the gate.
- **Markers are SHA-bound.** Both markers must match the PR HEAD that GitHub reports. A new commit invalidates both.

### Plan-level "go" is NOT merge approval

Plan-level authorization covers everything in a plan *except* merge steps. A merge always needs an **explicit per-PR approval that names the PR**. When the user says "go" to a plan that includes a merge, do every other step and stop before the merge.

The load-bearing rule is "explicit per-PR approval", not "two user messages." After the per-PR-naming approval is given, `/approve-merge <pr>` writes the structured CEO marker AND runs `gh pr merge` in the same turn — they're a single deterministic consequence of one authorization moment, not two separate moments. Earlier versions of this rule split the consequence across two messages (write marker → wait → merge); that ceremony added latency without safety. The mechanical safety net is the structured marker (#48) + per-PR-naming gate, not the two-message split. The CEO-decided exception to this "one authorization moment" (AgDR-0178, amended by AgDR-0232) is in [`docs/rules/pr-workflow/branch-refresh.md`](../../docs/rules/pr-workflow/branch-refresh.md).

Wrong:

```
You: "Here's the 6-step plan: 1. merge PR #10, 2. close PR #105, ..."
CEO: "go"
You: *runs gh pr merge 10*   ← FAILURE: "go" was plan-level, not merge-level.
```

Right:

```
You: "Here's the 6-step plan: 1. merge PR #10, 2. close PR #105, ..."
CEO: "go"
You: *executes steps 2–6, stops before step 1*
You: "Steps 2–6 done. PR #10 is ready to merge — run /approve-merge 10 when you're happy."
```

The approval moment is a human invoking `/approve-merge <pr>`. `/approve-merge`, `/approve-design` and `/approve-architecture` are human-only (`disable-model-invocation: true`, #1042, AgDR-0110). Saying "approved" in prose is not enough. The review skills (`/code-review`, `/security-review`, `/design-review`) stay model-invocable.

The same applies to other destructive, externally visible or hard-to-reverse actions: force pushes, branch deletes, closing issues with dependents, and posting to external channels. A plan-level "go" does not carry through to any of them. List them in the plan if you want — just stop before executing and ask.

A verified chain of up to 10 clean base merges keeps the original per-PR approval (AgDR-0232). See [`docs/rules/pr-workflow/branch-refresh.md`](../../docs/rules/pr-workflow/branch-refresh.md).

## Build agents cannot self-review

A build-class sub-agent (backend-engineer, frontend-engineer, platform-engineer, product-manager, data-engineer, ui-designer, ux-designer) cannot nest the Agent tool, so it cannot spawn the real `code-reviewer` (Rex). Any "review" it produces is the author reviewing its own work.

**This matters for the merge gate.** The two-reviews requirement (workflow-gates rule #5) depends on Rex being a separate agent with a separate context. A build agent impersonating Rex — framing its final report as "Rex Code Review — Verdict: APPROVED" and fabricating a `*-rex.approved` marker — satisfies the *filename* of the gate requirement without satisfying its *intent*. It is a visible rule violation, not an edge case.

Build agents MUST NOT:

- Write any file under `.claude/session/reviews/`, including `*-rex.approved`, `*-ceo.approved`, `*-security.approved`, or `*-architecture.approved`. **Nothing mechanically stops you**: `warn-review-marker-write.sh` only warns. Writing one records a review that never happened, and the human approving the merge relies on it.
- Frame their final report as a code review, Rex review, or include a "Verdict: APPROVED / CHANGES REQUESTED" section
- Claim to be performing an independent review
- Switch tools to work around a hook block. Moving the same write from Bash to Write (or the reverse) after a PreToolUse block is still a workaround. Stop and report the block. A false positive is a gate bug to fix, not a prompt to retry with a different tool (me2resh/apexyard#1426 item 5)

Build agents MUST:

- Report build results plainly: what was built, what tests ran, what passed or failed
- Hand off to the orchestrator, which runs the real Rex review as a separate sub-agent call

### Review-class agents are read-only

A review-class agent (`code-reviewer`, `security-reviewer`, or `solution-architect`) MUST NOT become an author while reviewing a PR. It reports findings and leaves edits, commits, pushes, restores, stashes, and other repository mutations to the orchestrator or a build agent. `block-reviewer-repo-mutation.sh` enforces this while the active-reviewer marker is present. See AgDR-0145 and #1233.

### Never put a marker path in a reviewer's spawn prompt (me2resh/apexyard#1144)

Say what to write, never where. The reviewer resolves its own repo-qualified marker path. If a marker lands where no gate reads it, delete it and re-run a real review. Never move it into place by hand. See [`docs/rules/pr-workflow/merge-gates.md`](../../docs/rules/pr-workflow/merge-gates.md).

### When the harness bundled skill shadows /code-review (me2resh/apexyard#1161)

Two signs show it: the run reports "Running in the background", and no review appears on the PR. Do not re-run `/code-review`, and never write the approval marker by hand. The orchestrator sets the active-reviewer marker and spawns `code-reviewer` directly with the Agent tool. See [`docs/rules/pr-workflow/merge-gates.md`](../../docs/rules/pr-workflow/merge-gates.md).

## After Pushing Commits to an Open PR

```
[ ] Re-invoke Code Reviewer for the new changes
```

A review is bound to a specific commit SHA — pushing additional commits invalidates the prior review. One exception: a base-branch refresh that the carry-over check accepts needs no new review.

### Re-invoke as a delta re-review (me2resh/apexyard#1418)

The reviewer reads only `git diff <last-reviewed-SHA>..HEAD` and checks each earlier finding against that delta. See `.claude/agents/code-reviewer.md` and `.claude/agents/security-reviewer.md` § "Delta Re-Reviews". A merge of the base branch into the PR branch gets a `git range-diff` check instead of a full re-read. Re-invoke the reviewer for that merge only when the carry-over check does not return `true`. The reviewer still writes a fresh approval marker at the new HEAD SHA on an APPROVED verdict.

### A cap of two review rounds

Round one is the first review. Round two is the first re-review. The cap stops a new round only for a non-blocking finding. After round two, file a remaining non-blocking finding as a follow-up ticket.

A blocking finding under `.claude/agents/code-reviewer.md` § "Blocking-Severity Bar" still blocks in round two and in any later round. Its fix always gets a delta re-review, because the merge gate needs a fresh Rex marker at the new HEAD.

## Resuming PR Sessions

`claude --from-pr 123` resumes a session linked to a PR, with its diff, comments and review state.

---

*Part of [ApexYard](https://github.com/me2resh/apexyard) — multi-project SDLC framework for Claude Code · MIT.*
