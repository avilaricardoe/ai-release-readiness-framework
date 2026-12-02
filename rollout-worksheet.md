# Rollout worksheet

Copy this file per release. Fill it in as the release moves. If a section is empty, the release is not past that gate, whatever the meeting said.

## Release

- Feature:
- Release owner:
- Target date:
- Model and version:
- Prompt version:
- Kill switch location and last tested date:

## Behavior spec

- Must always:
- Must never:
- Escalates to a human when:

## Gate 1: Sandbox

- Golden set size and pass rate:
- Must-never cases tested and result:
- Cost per interaction:
- p95 latency:
- Date passed:

## Gate 2: Staging

- Integrations tested:
- Failure paths tested and behavior on each:
- Tenant isolation result:
- Date passed:

## Gate 3: Shadow

- Shadow window and volume:
- Disagreement rate:
- Disagreements classified (feature wrong / human wrong / both fine):
- Must-never count (must be zero):
- Date passed:

## Gate 4: Pilot

- Pilot scope (who, how many, how long):
- Incidents and resolution:
- Escalation exercised on:
- Owner sign-off (name and date):

## Gate 5: Scale

- Eval schedule:
- Alert owner:
- Rollback runbook:
- Rollback last exercised:

## Skipped gates

- Gate skipped, reason, and who approved:
