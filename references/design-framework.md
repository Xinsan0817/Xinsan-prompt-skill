# Prompt specification and optimization framework

Use this reference when creating or refactoring a reusable, system, developer, or agent prompt.

## 1. Start from a requirement contract

Write one sentence:

```text
For [audience], use [inputs/evidence] to produce [deliverable] for [decision/use];
success means [observable criteria].
```

Resolve these questions before adding techniques:

1. What action or decision will the output support?
2. What is the minimum useful result?
3. What evidence, rule, or calculation makes an answer correct?
4. What typical, edge, missing, conflicting, and adversarial inputs exist?
5. Which error type is most costly?
6. Which constraints are hard and which are preferences?
7. How will a reviewer or program decide pass/fail?

## 2. Use the eight-block specification

### Outcome

Name the concrete artifact, audience, purpose, and dominant quality target. “Analyze this” is not an outcome; “identify three decision-relevant risks with evidence and next actions” is.

### Context

Include only information that changes the correct answer: audience knowledge, domain definitions, time/region scope, prior attempts, policies, and available tools. Context density matters more than length.

### Inputs

Name each input, variable, format, trust level, and missing-value behavior. Separate instructions from data. For long inputs, include document identifiers so evidence can be traced.

### Task

Use ordered steps only when order matters or intermediate artifacts can be inspected. Avoid vague verbs and ceremony. Specify operations such as extract, normalize, compare, rank, cite, or validate.

### Constraints

Separate:

- hard requirements;
- non-goals and forbidden actions;
- preferences;
- conflict priority.

State the replacement behavior for prohibited actions. Example: “When evidence is absent, return `unknown` and name the missing source” is executable; “do not hallucinate” is not.

### Output contract

Define sections or schema, field meanings, types, allowed values, ordering, granularity, length, and empty/error forms. If an API supports schema-constrained output, use it in addition to prompt text.

### Evidence and failure policy

Specify allowed sources, citation granularity, freshness, conflict handling, fact/inference separation, uncertainty language, refusal/escalation, retry behavior, and no-guess rules.

### Acceptance criteria

Turn requirements into checks. Include content checks, interface checks, safety checks, and performance constraints. Avoid unverifiable criteria such as “perfect,” “professional,” or “very detailed” without definitions.

## 3. Keep roles functional

Use a role only to define:

- responsibility;
- viewpoint or audience;
- tone;
- permission boundary;
- review function.

Prefer “You audit whether each claim is supported by supplied sources” over “You are a world-famous expert.” Role prestige does not add knowledge.

## 4. Preserve variables and message roles

Before editing, inventory:

- `{{double_brace}}`, `${shell_style}`, or platform template variables;
- system/developer/user message boundaries;
- examples and their labels;
- required output keys;
- tool names and parameters;
- safety and authorization rules.

Keep all unchanged unless migration is explicit. If changing an interface, provide an old-to-new mapping.

## 5. Control ambiguity

Use definitions, allowed values, boundary examples, and precedence. If examples contradict prose, repair one source of truth. Test paraphrases and reorderings when wording sensitivity matters.

Add few-shot examples only when they teach a decision boundary, format, or style that rules cannot define cheaply. Prefer a small diverse set to repeated near-duplicates.

## 6. Compress after specifying

Delete:

- repeated goals and rules;
- unused persona biography;
- claims that the model has abilities it does not have;
- dozens of micro-steps with no testable artifact;
- motivational language that does not affect behavior;
- contradictory demands such as “extremely detailed” and “under 100 words” without priority.

Retain all information needed for correctness, evidence, interfaces, safety, and failure handling.

## 7. Avoid unsupported “optimization” claims

Label the result accurately:

- “design-improved” after static review;
- “better on these cases” after comparative runs;
- “validated for the target distribution” only after representative held-out testing;
- “production-ready” only after safety, observability, rollback, and regression gates.

## 8. Model-specific adaptation

Treat these as runtime configuration, not universal prose:

- model and snapshot;
- temperature/sampling;
- max output;
- response schema;
- tool definitions;
- retrieval strategy;
- message hierarchy.

Verify current official model guidance before adding model-specific instructions. Retest after model or provider changes.
