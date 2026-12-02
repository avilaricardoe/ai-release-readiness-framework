# AI Release Readiness Framework

A five-gate release process for AI features. I built it running production voice and chat agents for small businesses, where a bad release answers a real customer's phone call wrong.

Traditional release gates assume deterministic software: the tests passed, so ship it. AI features break that assumption. The same build can answer differently tomorrow, a prompt edit can regress behavior no unit test covers, and the worst failures are silent. This framework replaces "the tests passed" with staged evidence that the feature behaves, at increasing levels of real exposure.

## The five gates

1. **Sandbox.** The feature works end to end against synthetic inputs. No real data, no real side effects.
2. **Staging.** The feature runs on production-shaped data in an isolated environment. The integrations are real, the targets are fake.
3. **Shadow.** The feature runs on real traffic but its outputs go nowhere. You compare what it would have done against what actually happened.
4. **Pilot.** A small, named slice of real traffic goes live, with a human watching and a kill switch tested before launch, not during the incident.
5. **Scale.** Full traffic, standing evals, and a named owner for whatever pages at 2 am.

Each gate has entry criteria, exit criteria, and required evidence: [gates.md](gates.md). The eval work that feeds the gates: [eval-checklist.md](eval-checklist.md). Copy [rollout-worksheet.md](rollout-worksheet.md) for each release and fill it in as you go.

## What this is not

It is not a compliance document or a maturity model. It is the process I actually run. Skip a gate when the blast radius is genuinely small, but write down that you skipped it and why. The written skip is what saves you in the postmortem.

## Related

- [model-swap-checklist](https://github.com/avilaricardoe/model-swap-checklist): the same discipline applied to swapping the model underneath an existing feature.
- [eval-gated-ci](https://github.com/avilaricardoe/eval-gated-ci): a GitHub Action that blocks merge when the eval score regresses.

Maintained by Ricardo Avila. I work as an AI delivery lead and senior TPM in Austin, TX; more at [512ai.co](https://512ai.co).
