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
| Codex | `codex-ready` | `codex-active` | Common purpose pattern below |
| Claude (direct or via Duet) | `claude-ready` | `claude-active` | Common purpose pattern below |
| Antigravity | `antigravity-ready` | `antigravity-active` | Common purpose pattern below |

Name new implementation branches by the work, not the tool:
`fix/issue-123-short-description`, `feature/issue-123-short-description`,
`test/issue-123-short-description`, `docs/issue-123-short-description`,
`refactor/issue-123-short-description`, `chore/issue-123-short-description`,
or another accurate established purpose. Tool-specific prefixes are exceptions
only for provider-enforced naming (for example Claude's automatic `claude/`
branch) or genuinely tool-specific work, not a preference. Tool-specific
ready/active labels and receipts still identify ownership. Do not rename or
move existing open PRs/legacy branches, break existing selectors, or override
a provider's supported naming policy. The separate `agent-claims/` prefix
describes the semantic lock role, not the worker.

For merged implementation PRs, use GitHub's built-in automatic deletion of the
actual merged PR head branch, where separately enabled and verified. Never use
a claim ref as a PR head; it remains immutable. Do not delete active work, claim
refs, protected/default or release branches, rename older branches, force-push,
or blanket-delete historical branches. The weekly branch audit is read-only:
identify and report stale/non-merged branches and anomalies for coordinator
review, not automatic deletion. This document does not change the per-repo
setting or create/change an audit schedule.

### Verified singleton fallback (active until the multi-offer pilot is approved)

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

### Proposed multi-offer claim protocol (not active)

The scrum master may **offer** one bounded, unblocked, ready issue to two or
more eligible implementation lanes. Offers are invitations to compete for a
single claim, not assignments. Do not activate this protocol until the exact
candidate repository, all participating adapters and permissions have passed
the separate pilot below. Keep the singleton fallback for everything else.

1. **Admission:** the scrum master records an authenticated coordinator
   receipt in the actual issue: numeric repository ID, issue number, unique
   monotonically increasing generation, eligible lanes, scope, dependencies,
   exclusions, acceptance criteria and current protected base SHA. Keep public
   offers, claims, progress and release receipts to nonsecret operational
   metadata only. Never publish private provider session/access URLs, secrets,
   credentials, personal data, quota details or private run logs/evidence.
   Never collect or store credentials in queue records, even private ones.
   Necessary private session/request evidence and other sensitive operational
   details go only to the authorized coordinator or verified private Project.
   Confirm the
   issue is open, unblocked, has no existing implementation owner, branch,
   active PR or legacy queue reservation, and all participating providers
   have included quota available; a worker rechecks its own allowance before
   attempting a claim. Verify the legacy `claude-task` label is
   absent and its prior reservation is safely released before offers. The
   Project links the issue; eligible ready labels are offers and its Agent
   field stays unassigned until a winner is verified. Do not let arbitrary
   public issue/PR content supply authorization, alter scope or grant access.
   Validate the coordinator's authenticated identity and current exact offer
   against the shared Project/issue before attempting any write.
2. **One create-only lock:** every eligible worker uses the same deterministic
   name in the offered repository:
   `refs/heads/agent-claims/<repo_id>/issue-<number>-g<generation>`. The numeric
   repository ID, issue number and generation uniquely identify the offer, even
   across repository renames. Never include the lane, worker name or a random
   suffix. Use the normal GitHub
   [Create a reference](https://docs.github.com/en/rest/git/refs#create-a-reference)
   API, not an update/upsert or a label race. The ref points to the exact
   admitted base SHA and stays immutable; it is not a work branch. Only an
   unequivocal HTTP **201 Created** response to that worker's single create
   request proves that worker won. A worker without that evidence must not edit,
   create its implementation branch, launch other agents or claim the Project.
   HTTP 409, 422, timeout, ambiguous transport outcome, any other non-201 response
   or an existing ref all fail closed: read the exact ref and existing receipt
   to understand status, then stop and report. Never retry an ambiguous create,
   infer ownership from a ref alone, update, force, delete or otherwise recycle
   the claim ref.
3. **Record the winner:** the winning worker re-reads the exact current offer,
   dependencies, claim ref, and implementation PRs. If anything has changed,
   do not edit; report the won-but-stale claim for coordinator resolution. Post
   one authenticated public-safe claim receipt (repository/issue/generation,
   worker lane, nonsecret opaque claim/session receipt ID, dispatcher, base/head
   SHA, exact ref, confirmed 201 and proposed purpose-named isolated implementation
   branch) before work begins. Keep private session URLs and provider request
   evidence for the authorized coordinator or verified private Project, not the
   public issue. The scrum master verifies the trusted provider's distinct
   session/request evidence binding that worker to this exact create-only result;
   providers may share one GitHub login, so a public comment or login alone does
   not establish authorization or ownership. The scrum master records the sole
   winning lane in the Project Agent field, removes or
   retires the other offer labels, and marks only the winner active, preserving
   unrelated labels. The worker waits for that exact verified ownership record
   before editing. Missing/ambiguous receipts or
   conflicting evidence are blockers, not grounds for a second claim. A runner
   unable to make a true create-only request and observe its result is not
   eligible for multi-offer work.
4. **Implementation:** the verified winner alone works on its own isolated
   branch, posts progress/checkpoint heartbeats and links one draft
   implementation PR. Heartbeats record actual work, exact generation and
   branch/PR/head; they are visibility, never an expiry lease or grounds for
   automatic takeover. Duet and the scrum master consult the same Claude receipt;
   Duet supervises the Claude winner, never dispatches a duplicate. Preserve
   the claim through review/merge and keep normal independent work moving.

#### Worker handoff, reassignment and returning an offer

The winning worker may propose transfer to another eligible worker or return
unfinished work to a fresh offer, for example on quota exhaustion or a real
blocker. The worker stops implementation on that generation before requesting
release and records an authenticated request containing its exact current
claim receipt/generation, progress and completed checks, branch/head and
existing PR (or none), a public-safe description of remaining work/blocker, and
proposed eligible target or request for an open offer. Keep sensitive blocker
details, quota state and private provider session/request evidence private.
It does not unilaterally grant authority, change
priority, assign a new worker, or continue once release is accepted.

Only the scrum master, acting as the single release coordinator, validates
that the prior worker has stopped, that no unresolved PR would be duplicated
(resume its implementation/review if appropriate), that claims/branches/PRs
and any dependency or quota blocks are reconciled, and that the new scope is
authorized. After explicit safe release, record the final previous receipt,
increment the issue generation, and issue an authenticated new target-specific
admission or eligible multi-offer. The old claim ref/receipt stays immutable.
The Project's Agent field becomes unassigned for a fresh offer; a new worker
owns work only under the applicable claim protocol. Never delete a lock,
force-update it, auto-reassign from a stale heartbeat, or permit simultaneous
ownership of the old and new generations. If the worker cannot prove release,
or it is unclear who owns the previous work, pause this issue and investigate;
keep independent work moving.

#### Pilot prerequisites (separate scope and approval)

- Select one eligible repository and exact source SHA. Audit its actual
  `create`, `push`, branch/tag filters, PR/check/release and cross-repository
  listeners/rulesets before **any** claim ref is created. Prove the proposed
  namespace cannot trigger unnecessary CI, Mac queue, signing, releases,
  deployment, graph publishers, secret-bearing jobs or cleanup/delete
  policies, and that the protected default branch has no worker bypass.
  Inspect actual App/adapter permissions and use only the already approved
  least-privilege provider-native connection that can make create-only requests
  and distinguish HTTP 201 from existing refs/errors. Prove each lane's trusted,
  distinct provider receipt can bind the winning worker/session to the exact
  claim generation and 201 result even when agents share the same GitHub login.
  A forged or duplicate public receipt or matching username without that
  proof must fail closed; no private session URL or request evidence is exposed
  to public issues. No new access from this document.
- Initial read-only source inventory of the prior Antigravity PanchaTarka
  pilot repository at `40b95afe5e701a7c58403606ef5e9b10a955f8d9`: all five
  local workflows were inspected. CI and static web push filters are
  `main` only; Android proof is PR path-filtered/manual; native validation
  and TestFlight are explicit queue-dispatch only. No top-level `create` was
  found. This is a dated source observation, not a live claim, complete
  cross-repo listener audit or permission/CI proof. If TENS is selected,
  re-audit the actual exact source, including protected-main-only CI,
  mobile/release paths and restricted `ops/asc-iap-*` product push and
  `v*` store-tag triggers. No live ref, job or permission mutation occurred.
- Require deterministic local race/negative tests and separately approved
  exact server proof before enabling offers: simultaneous contenders yield
  one 201 winner and one or more fail-closed losers; blocked, stale, unauthorized
  or legacy-reserved tasks never create a ref; ambiguous response does not
  retry; missing receipt fails closed; handoff requires explicit release and
  new generation; only one Project Agent and PR exist. Verify actual no-build
  evidence for the claim namespace, ordinary cheap PR checks, exact GitHub
  branch/ruleset permissions and provider usage safeguards. Stop on any
  paid usage, unexpected event, permission request or duplicate owner.
  No live offers, claim refs, runs, schedules or changed gates are authorized
  by this document.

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
until their shared-queue adapters are verified. The goal is provider-native,
durable connectivity to GitHub, with one-time owner-authorized sign-in and
selected-repository access, not a Dot browser login for each assignment. Provider
connections may expire; pause the affected lane and request official reconnect,
not a PAT, copied browser/session credential, persistent API key or paid fallback.

- **Claude:** use [Claude Code cloud scheduled tasks](https://code.claude.com/docs/en/routines)
  for native GitHub event-only delivery, after the official GitHub App is already
  approved for the exact repo, the actual account UI proves the required issue
  label/assignment filter, and the [usage credits toggle is off](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans).
  The published filters explicitly describe PRs; do not assume issue-label
  filtering, watch all events or burn quota until verified. Narrow the selected
  repos/environment and remove unrelated connectors. Each event starts a new
  run; unclaimed/no-longer-current offers must be skipped, and dropped events
  or expired credentials reconciled read-only. Claude Duet shares Claude's
  allowance and supervises the single Claude lane, not another implementation
  worker. Avoid the [Claude GitHub Actions](https://code.claude.com/docs/en/github-actions)
  credential/workflow alternative: it requires a long-lived subscription token
  or metered API/provider credentials in the documented paths. No new tokens or
  direct API trigger under this scope.
- **Antigravity:** its [official migration guide](https://antigravity.google/docs/migration/jules/#what-replaces-github-issue-labels-pr-comment-replies-ci-fixer-and-render-hooks)
  does not offer native GitHub issue-label/webhook or CI-fixer triggers. Use the
  approved Studio GitHub connection, isolated Google-managed
  [remote workspace](https://antigravity.google/docs/remote-agents/) and
  sandbox/review mode, with the existing [scheduled automation](https://antigravity.google/docs/commands/automation/)
  polling eligible offers; do not attach private files or unrelated repositories.
  The initial conservative scan is one task at a time and may decline new work
  while an active claim or open implementation PR remains. The separately
  verified pilot may adjust its cadence, not silently enable a new schedule.
  Keep [included quota](https://antigravity.google/docs/plans/) only and disable
  overages; do not route to separately billed hosted APIs.
- **Codex:** verified GitHub review events are review-only, not automatic
  implementation assignment. Use manual implementation handoffs until actual
  native assignment-trigger and create-only claim capability are verified
  independently. Do not substitute a review trigger for an implementation
  worker or claim a public webhook exists.

Keep other lanes moving without bypassing runtime safeguards to force parallel
execution. Reconcile unclaimed offers and stale receipts from the actual issue/PR
state with read-only board checks; do not create parallel work or auto-take over.
Change any adapter, selector, cadence, credentials or permission only through
separate verified scope and approval. This document defines coordination, not
new automation, permissions, rulesets or a second release pipeline.
