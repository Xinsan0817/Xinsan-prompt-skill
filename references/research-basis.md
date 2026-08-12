# Research basis and GitHub influences

This skill combines the local evidence-driven guide `高质量Prompt写作与评测_证据驱动完整指南.md` with mechanisms extracted from prominent public GitHub projects. Repository popularity was used for discovery, not as proof of correctness.

## GitHub snapshot

Star counts were retrieved through the GitHub Search API on 2026-08-13 and will change over time.

| Repository | Stars at snapshot | What was transferred into this skill |
|---|---:|---|
| [f/prompts.chat](https://github.com/f/prompts.chat) | 167,049 | examples as reusable assets, variables, prompt provenance; collections are inspiration, not validation |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 77,437 | technique taxonomy, explicit applications, risks, and model-dependent selection |
| [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | 37,637 | practice-first learning, failure-mode troubleshooting, progressive complexity |
| [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) | 37,144 | optimize a program against a metric and data; synthesize instructions/examples only within an evaluation loop |
| [linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer) | 33,103 | distinguish system and user prompt optimization; preserve variables; analyze, evaluate, compare, rewrite, and version |
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | 32,969 | prompt management, trace-based debugging, datasets, experiments, and version control |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | 24,170 | test-driven prompt engineering, declarative assertions, model comparison, CI regression, and red teaming |
| [langgptai/LangGPT](https://github.com/langgptai/LangGPT) | 12,423 | modular structured prompts with goals, rules, workflow, and initialization; use sections selectively rather than ceremonially |
| [microsoft/promptflow](https://github.com/microsoft/promptflow) | 11,218 | link prompts, code, and tools; move from prototype through batch evaluation to deployment and monitoring |
| [brexhq/prompt-engineering](https://github.com/brexhq/prompt-engineering) | 9,576 | production-oriented context, delimiters, citations, programmatic consumption, and the rule that hidden prompts are not secrets |
| [gepa-ai/gepa](https://github.com/gepa-ai/gepa) | 6,093 | trace-informed reflection, targeted mutation, evaluation budgets, and retaining Pareto trade-offs |

## Deliberate departures

The skill does not copy a single project's house template. In particular:

- It does not require a role, biography, skill list, or initialization block for every prompt.
- It does not assume a longer prompt is better.
- It does not execute the task embedded in a prompt that is being optimized.
- It does not claim improvement without cases and measurements.
- It does not use leaked system prompts as design authority.
- It does not treat LLM self-critique as reliable without a rubric, traces, tests, or external evidence.
- It does not treat Markdown/XML delimiters as a security boundary.

## Evidence hierarchy

When guidance conflicts, use this order:

1. the user's explicit requirements and target-system constraints;
2. current official documentation for the named model/platform;
3. reproducible results on the user's representative cases;
4. peer-reviewed or clearly scoped original research;
5. maintained open-source implementation documentation;
6. community templates and anecdotal examples.

GitHub Stars indicate visibility and adoption, not empirical validity. Preserve source scope and retest all imported patterns in the target environment.
