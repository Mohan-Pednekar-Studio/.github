# Studio independent agent work queue

The [Studio Delivery Project](https://github.com/orgs/Mohan-Pednekar-Studio/projects/1/views/1)
and linked GitHub issues are the shared control plane for all Studio games and
reusable components. The Studio scrum master coordinates the entire backlog,
delegates implementation to Codex, Claude and Antigravity, and owns cross-game
priorities, dependency conflicts, review follow-up, protected merges and release
verification. The scrum master can also assign Claude directly. Claude Duet
coordinates **only Claude**, alongside the scrum master; it is not a fourth
implementation worker and does not assign work to the other lanes. Both
coordinators must respect the same visible Claude issue claim and linked PR.

## Admission and priority

- Delegate first. Give each issue an exact repository, bounded scope, acceptance
  criteria, prerequisites and exclusions. Check existing issues, claims, running
  tasks, branches and PRs before assigning it. Do not implement the same scope
  twice; split larger work into genuinely independent linked issues.
- Repair broken delivery/Nightly checks and security blockers first, then finish
  already-started work and review findings, then upcoming release features;
  lower-value restructuring comes last. Within a tier, follow the existing
  `priority:high` / normal / `priority:low` and `size:S`, `size:M`, `size:L`
  conventions where present. Never dispatch blocked or superseded work; record why it is blocked
  rather than repeatedly burning quota on the same dependency.
- Use the Project to show progress and dependencies; link the actual issue and
  PR rather than creating a second source of task truth. One issue has one
  implementation owner at a time. An independent reviewer is not another
  implementation owner.

## Worker claims and handoff

Use these repo-local labels and branch patterns for the shared queue. Only the
Antigravity labels were verified in the initial pilot; the other pairs are the
intended convention, not a claim of an installed integration or existing labels.
Do not rename or move existing open branches or PRs to fit the new patterns.

| Implementation lane | Ready label | Active label | Isolated branch |
| --- | --- | --- | --- |
| Codex | `codex-ready` | `codex-active` | `codex/issue-<number>-<slug>` |
| Claude (direct or via Duet) | `claude-ready` | `claude-active` | `claude/issue-<number>-<slug>` |
| Antigravity | `antigravity-ready` | `antigravity-active` | `antigravity/issue-<number>-<slug>` |

- The scrum master admits an issue to exactly one lane: one ready label and no
  active label. Either coordinator may dispatch work to Claude, but checks the
  other's current claim, session and PR before dispatch. Record the dispatcher,
  intended worker and branch in an issue comment and re-read it before launching
  the worker. Where an adapter or label is not yet available, the explicit
  comment serves as the manual claim; an unlabelled issue is never automatically
  available. No worker self-assigns outside the admitted queue.
- A worker checks its issue is open, unblocked, assigned to its lane and not
  claimed by another worker or linked to an existing implementation PR. Read
  `AGENTS.md`, the Game Constitution, current protected main and the issue.
  Confirm the dispatch claim by replacing its ready label with its active
  label (or update the manual claim comment), preserving unrelated labels, and
  comment with the worker and intended branch. Re-read the issue, labels and PRs
  before editing; GitHub label updates are not an atomic lock, so coordinators
  serialize assignment for that issue. If a competing claim appears, do not
  launch; a running worker stops on that issue until the scrum master resolves
  the collision. Never take or edit another worker's branch.
- Work in an isolated checkout and link the issue from one draft PR. Verify local
  cheap checks, write actual evidence and mark the PR ready when the work is
  complete. Keep the issue's active ownership linked to that PR throughout
  review; the scrum master clears it on merge/closure or explicitly reassigns
  it after releasing the previous claim. A failure before PR creation leaves
  a concrete blocker/comment; only the scrum master requeues or reassigns.
- A ready PR frees a worker to pick up independent authorized work while checks
  and review run, provided its runtime allows another isolated invocation.
  Handle returned review findings on the original PR without restarting or
  duplicating the issue. Do not wait globally for a build, queued task or review;
  only real dependency, failed checks, unresolved review, safety/permission or
  owner decisions block affected work. Never cancel an immutable in-flight build.

### Existing TENS backlog compatibility

TENS already uses `claude-task`, `blocked`, `priority:*` and `size:*` labels;
its legacy scheduled maintenance selectors (including the Devin workflow) read
`claude-task`. These labels and selectors are not changed by this protocol.
Treat every `claude-task` issue as reserved to that legacy queue until the scrum
master verifies it has no active worker/branch/PR and explicitly transfers it.
Remove the legacy selection label before admitting it to a new lane; never
combine it with a new `*-ready`/`*-active` claim. Do not bulk migrate the legacy
backlog, introduce a new automated selector or make Duet run legacy jobs in
parallel without a separate verified migration.

## Verification and authority

Eligible work includes scoped presentation, tests, accessibility, documentation,
engine/tooling changes and dependency analysis. Shared puzzle mechanics and
game catalogues remain single-source; native rendering may adapt to platform.

- The worker runs cheap repository-specific Linux/host checks and normal
  visible-control tests. Report actual commands/results, exact head SHA, affected
  paths, acceptance evidence, and unresolved or unverified platform limitations.
  Do not invent native/device proof from host tests or rely on hidden controls.
- The scrum master checks exact-head independent review and required protections,
  routes feedback to the owner, and merges only when authorized and eligible.
  A self-review is not independent approval. No forced merge, bypass, direct main
  push, PR Mac runner, active-build interruption or premature completion claim.
- In updates, distinguish Pending, In progress, Merged (protected main SHA), and
  Shipped (verified available in TestFlight). Record actual Android/web and other
  platform artifacts separately; do not infer delivery from a green check.
- Workers do not provision accounts, administer GitHub Apps, read secret values,
  use PATs or signing/release credentials, alter central queue or production
  settings, dispatch Mac runners, distribute apps, deploy to production, or
  create new schedules. Any narrowly scoped CI improvement must be separately
  assigned and reviewed without changing live release authority. Antigravity's
  existing pilot scope excludes workflow changes. Use included quotas only;
  stop and report when exhausted, never enable paid credits or overages.

## Runtime and rollout

Codex tasks and Claude tasks (direct or through Duet) may be handed off manually
until their shared-queue adapters are verified. The Antigravity remote worker uses its
approved Studio GitHub connection, isolated workspace and sandbox/review mode;
do not attach private files or unrelated repositories. Its initial conservative
scheduled scan is one task at a time and may decline new work while an active
claim or open implementation PR remains. Keep other lanes moving; do not bypass
that runtime's safeguards to force parallel execution. Change any adapter,
selector, cadence, credentials or permission only through separate verified
scope and approval. This document defines coordination, not new automation,
permissions, rulesets or a second release pipeline.
