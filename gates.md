# The five gates

Each gate lists entry criteria (what must be true to start), exit criteria (what must be true to advance), and evidence (what you write down). Evidence goes in the rollout worksheet, not in someone's head.

## Gate 1: Sandbox

Purpose: prove the feature works at all, end to end, with nothing real attached.

Entry:
- The behavior spec exists, including the must-always and must-never lists.
- A golden set of at least 20 representative inputs exists, with expected outcomes.

Exit:
- Every golden input produces an acceptable output.
- Every must-never case refuses or escalates correctly.
- Cost per interaction and latency are measured, even roughly.

Evidence: golden set results, cost and latency numbers, the spec version tested.

## Gate 2: Staging

Purpose: prove the integrations, not just the model. Real APIs, real auth, real data shapes, fake targets.

Entry: Gate 1 passed on the build that is going to staging, not an older one.

Exit:
- Full happy path runs against real integrations with test accounts.
- Failure paths tested: the downstream API times out, returns an error, returns an empty result. The feature degrades on purpose, not by accident.
- Auth and tenant isolation verified: one test tenant can never see another's data.

Evidence: the integration test list with pass or fail per row, and what happens on each failure path.

## Gate 3: Shadow

Purpose: prove behavior on real traffic without real consequences.

Entry: Gate 2 passed. Output suppression is verified, not assumed: confirm the kill path by inspection and by test.

Exit:
- The feature has shadowed enough real traffic to cover the input distribution, not a quiet afternoon. For a low-volume system that can mean a week; volume matters more than days.
- Disagreements between the feature's output and the human or legacy outcome are reviewed and classified: feature wrong, human wrong, or both acceptable.
- No must-never output appeared in shadow, at all. One is a gate failure, not a note.

Evidence: shadow volume, disagreement rate, classification of every disagreement, zero must-never count.

## Gate 4: Pilot

Purpose: first real exposure, small enough to watch every interaction.

Entry:
- Gate 3 passed.
- The kill switch is tested live: flip it, confirm the feature is off, flip it back.
- A named human owns the pilot and reads every transcript or output during it.

Exit:
- The pilot slice ran for the agreed window with no unresolved incidents.
- Escalation worked at least once, deliberately triggered if it never happened naturally.
- The customer-visible quality is acceptable to the owner, in writing.

Evidence: pilot scope, duration, incident list, the owner's written sign-off.

## Gate 5: Scale

Purpose: full traffic with the watching made permanent.

Entry: Gate 4 passed and sign-off recorded.

Exit criteria here are standing, not one-time:
- Evals run on a schedule against production behavior, not just in CI.
- Someone owns the alert channel and the model vendor's deprecation notices.
- The rollback path is documented and has been exercised at least once.

Evidence: the eval schedule, the owner's name, the rollback runbook link.

## Skipping gates

Allowed. Internal tools with no customer exposure can often go sandbox, pilot, scale. Write the skip and the reason in the worksheet. The rule is not "always run five gates", it is "never skip one silently".
