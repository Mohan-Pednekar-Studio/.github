# Studio independent agent work queue

This protocol is shared by all Studio games and applies to an Antigravity worker
without granting it release privileges. GitHub Issues and the Studio Delivery
Project are the record of ownership and progress; no second release pipeline.

## Admission, ownership and handoff

- A coordinator labels a narrowly scoped, unassigned task `antigravity-ready`
  only after checking its dependencies and other agents' active branches/PRs.
  Each issue includes exact scope, acceptance tests and source repository.
- One Antigravity invocation at a time claims at most one eligible issue. Read
  AGENTS.md, the Game Constitution, source main and existing PRs first.
  If a claim already exists, CI is blocked, work is superseded, or another
  worker owns it, skip. Never independently implement the same task twice.
- Preserve unrelated labels when moving `antigravity-ready` to
  `antigravity-active`. Add a progress comment with issue number and intended
  branch. Work on `antigravity/issue-<number>-<slug>`; do not edit main or
  another worker's branch. Leave ownership with an opened PR; do not requeue
  it until it is closed/reassigned. If a run fails without a PR, leave a
  concrete reason and return ownership to the coordinator.
- Run the repository's cheap Linux/host checks and normal visible-control
  tests. Open a draft PR with actual tests and evidence, exact impacted paths,
  constraints, and what remains unverified. Mark ready when checks pass;
  continue independent work on the next eligible issue only after the current
  invocation ends. Independent protected review and merge remain central.

## Scope boundaries

Eligible tasks: Android or web presentation, test coverage, accessibility,
documentation, dependency analysis, independent review, and isolated
engine or tooling improvements explicitly assigned by the coordinator.
Shared puzzle mechanics and per-game catalogues remain single-source;
native rendering may adapt to each platform.

Do not use Apple signing, distribution, production deployment, GitHub App
administration, PATs, secret values, store metadata, release credentials,
central queue changes, direct Mac runner dispatch, automated merging, or
paid service changes. No PR Mac jobs, forced hidden UI input, fake proof,
check bypass, cancellation of an immutable in-flight build, or AI overages.
Use included quota only; if exhausted, stop and report once rather than
retrying or enabling credits. Do not autonomously create new schedules or
credentials. Keep an isolated workspace and respect existing repo rules.

## Runtime

Use personal Antigravity Remote Agents with the existing GitHub connection;
check permission and quota settings, use sandbox/review mode and do not attach
private files or unrelated repositories. If the account supports persistent
cloud automations within its existing plan, schedule one nonoverlapping task
scan at a conservative cadence; otherwise use manually started remote sessions.
Do not enable pay-as-you-go or paid credit overages. The coordinator controls
the queue and handles review feedback, merges and release verification.
