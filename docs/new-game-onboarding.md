# New game repository checklist

Use this before creating or connecting a Studio game. A checked item means it was actually verified; it is not approval to provision, distribute, or spend.

## Identity and repository

- [ ] Confirm the canonical product name, intended audiences, supported platforms, and repository name with the owner.
- [ ] Create in [Mohan-Pednekar-Studio](https://github.com/Mohan-Pednekar-Studio) with explicitly approved visibility and license; public source is not an open-source license. Confirm repository ID, default branch, description, and `repo_type: Game`.
- [ ] Keep one product repository with separate `ios/`, `android/`, and `web/` source/build directories; move engines or components to separate repositories only when there is genuine reusable functionality. Adopt the shared [PuzzleCore](https://github.com/Mohan-Pednekar-Studio/puzzlecore) engine when the game needs its supported neutral mechanics, rather than duplicating them. Use product-specific branding and profiles.
- [ ] Link the product and support information to the [Studio community](https://github.com/Mohan-Pednekar-Studio/community). Verify the inherited [community standards and templates](https://github.com/Mohan-Pednekar-Studio/.github) and any deliberate local overrides. Do not put user data in public reports.

## Checks and isolation

- [ ] Reuse the neutral [main-branch ruleset template](https://github.com/Mohan-Pednekar-Studio/ci-toolkit/tree/main/templates/main-ruleset). Before activating it, prove the exact always-run Linux check context against code and documentation-only changes; unknown paths must not bypass tests. No Mac runner for PR checks; prove a path-aware Android-only or other non-iOS change needs no Mac admission before skipping it.
- [ ] Use least-privilege GitHub Apps and immutable reviewed workflow/action references; no new PATs. Verify dependency alerts/security updates, secret scanning/push protection, private vulnerability reporting, and content-report intake only where available and approved.
- [ ] Register verified product and repository identities with the delivery controller only after exact review. Keep Dev, Nightly, Public, and RC builds distinct; active builds use an immutable source SHA, with normal post-merge admissions considering only eligible latest green candidates.

## Distribution

- [ ] Confirm product-specific app identities and actual rollout profiles; public release is separate from Internal Dev. Verify App Store Connect / Play Console access without copying credentials.
- [ ] Use game-qualified tester group names consistently: Internal `<Game> Dev` and `<Game> Nightly`; External `<Game> Public` and `<Game> RC`. Consult the approved assignment record manually at onboarding; never commit personal tester data or automatically sync memberships.
- [ ] If an approved public web copy is needed, publish the exact verified solo artifact, retain the appropriate testing/progress notice, and verify the new host and release receipt. Review any environment/branch policies with the actual deployment workflow; no empty environment or production approval bypass.
- [ ] Record actual checks, release receipts and canonical URLs. Keep paid usage blocked; do not claim a build is shipped until TestFlight availability has been verified.
