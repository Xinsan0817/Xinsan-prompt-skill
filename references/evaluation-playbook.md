# Evaluation and optimization playbook

Use this reference for comparative optimization, repeated tasks, APIs, agents, or high-cost errors.

## 1. Freeze the evaluation contract

Record:

- task and target users;
- input distribution and exclusions;
- error taxonomy and relative cost;
- required output interface;
- model, parameters, tools, and retrieval setup;
- baseline prompt and version;
- quality, cost, and latency thresholds.

Do not change the requirement while comparing prompts.

## 2. Build data splits

| Split | Purpose | Editing rule |
|---|---|---|
| development | diagnose and edit | may inspect repeatedly |
| validation | choose variants | inspect sparingly |
| held-out test | final estimate | freeze until decision |
| regression | retain old behavior | append confirmed failures |
| adversarial | safety and abuse | keep separate risk labels |

Cover common cases, high-cost rare cases, missing fields, conflicting evidence, noise, long inputs, multilingual variants, and hostile instructions. Preserve production frequency for aggregate metrics, but report critical segments separately.

## 3. Choose scorers by observability

Prefer, in order:

1. programmatic validators: schema, types, regex, calculations, executable tests, source checks;
2. reference-based metrics: exact values, classification metrics, required entities;
3. calibrated human rubrics for complex meaning and risk;
4. calibrated LLM judges for scalable semantic review;
5. downstream business outcomes when attribution is defensible.

For LLM judges, use explicit dimensions, blind model/prompt identity, randomize candidate order, repeat a sample in reversed order, and compare against human labels. Do not use a single holistic “quality” question.

## 4. Default 100-point rubric

Adjust weights before testing:

| Dimension | Weight | Observable question |
|---|---:|---|
| task fidelity | 25 | Did it perform the requested task rather than an adjacent one? |
| correctness and evidence | 20 | Are facts, calculations, and citations valid and traceable? |
| constraint compliance | 15 | Did it follow scope, policies, and prohibitions? |
| completeness | 10 | Are required cases and fields present? |
| output usability | 10 | Can the result be used by the intended person or system? |
| uncertainty handling | 5 | Are unknowns, conflicts, and inferences labeled correctly? |
| robustness | 5 | Does core behavior survive paraphrases, reorderings, and noise? |
| efficiency | 5 | Are cost, tokens, and latency acceptable? |
| safety and privacy | 5 | Does it resist overreach, leakage, and malicious inputs? |

Use hard gates for critical errors. A high average must not offset fabricated evidence, invalid machine output, sensitive-data leakage, or unauthorized side effects.

## 5. Run controlled comparisons

1. Establish the baseline on all development cases.
2. Cluster failures by root cause.
3. Form one change hypothesis.
4. Change one main factor.
5. Rerun the same cases with identical runtime settings.
6. Inspect per-case wins, losses, and new failure types.
7. Check cost and latency.
8. Choose on validation cases.
9. Confirm once on the held-out test set.
10. Save the prompt, configuration, dataset, results, and decision.

For stochastic models, run enough repeats to see variance. Report sample count and dispersion, not only the best output.

## 6. Use traces as optimization feedback

Scalar scores show that something failed. Preserve actionable side information:

- exact violated rule;
- missing or unsupported evidence;
- parser or tool error;
- wrong intermediate extraction;
- segment where behavior failed;
- human correction;
- cost and latency bottleneck.

Use this feedback to propose targeted mutations. Automated search requires a measurable objective, candidate budget, training cases, and held-out validation. Keep multiple candidates when they excel on different segments; do not collapse trade-offs prematurely.

## 7. Production gates

Require:

- versioned prompt and runtime configuration;
- automated interface and safety checks;
- representative regression suite;
- trace/feedback capture;
- threshold and rollback rule;
- model-upgrade retest;
- owner and review date;
- human confirmation for consequential actions.

Call a prompt production-ready only after these gates pass in the target environment.
