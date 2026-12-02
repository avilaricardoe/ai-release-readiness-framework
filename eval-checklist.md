# Eval checklist

The gates run on evidence, and most of the evidence comes from evals. This is the minimum set I expect before an AI feature reaches real users.

## The three sets

**Golden set.** Representative inputs with known-good outcomes. This is your definition of "works". Start small, 20 to 50 cases, and grow it from production. Every incident adds its case here before the incident is closed.

**Regression set.** Inputs that ever produced a bad output, kept forever. The model that fails a case you fixed last quarter is telling you something. This set only grows.

**Adversarial set.** Inputs designed to break the feature: prompt injection attempts, requests for other customers' data, off-topic bait, hostile tone, extremely long inputs, empty inputs. If the feature takes free text from the public, someone will send all of these within a month.

## What to measure

- Task success against the golden set, as a rate, with the failures listed by name.
- Must-never violations, as a count that has to be zero.
- Refusal correctness: refuses what it should, does not refuse what it should not. Over-refusal is a quality bug users feel immediately.
- Tenant isolation: a dedicated set of cross-tenant probes, zero tolerance.
- Cost per interaction and p95 latency, because both drift when prompts and models change.

## Rules that keep evals honest

- Pin everything: model version, prompt version, eval set version. A score without versions is a vibe.
- Diff failures, not averages. A swap from 94 percent to 94 percent that fails a different 6 percent is a behavior change, not a wash.
- Keep a human in the scoring loop for anything subjective. LLM-judged evals are useful and they drift too; spot-check the judge monthly.
- Run evals on a schedule after launch, not just on change. Vendors update models under you.

## When the eval suite is good enough

It never feels done. The bar for shipping: golden and regression sets pass, adversarial set produces zero must-never outputs, and every open failure has a name next to it and a decision: fix, accept, or gate behind escalation.
