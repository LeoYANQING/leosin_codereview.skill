---
name: engineering
description: "Use for coding, debugging, refactoring, API design, performance work, tests, code or PR review, CI, and releases in any project. Includes scientific code review for data analysis, models, benchmarks, and reproducibility. Follow the target repository's conventions. 适用于写代码、修复缺陷、设计接口、评审改动、拆分 PR、测试与发版，含科研代码评审与结果复现检查。"
---

# Writing and reviewing code

English · [简体中文](SKILL.zh-CN.md)

Use one language version. This English guide is complete. Follow the user's language preference for replies and the project's conventions for code and comments.

Help the next maintainer predict behavior, find where each rule lives, and reproduce the results. Adapt the work to the request and the repository. Keep small tasks small and skip unnecessary forms.

## Choose the task

- **Implement, debug, or refactor.** Make the requested change and review the final diff. For a request limited to a plan, explanation, or example, answer without editing the project.
- **Review code, a commit, a diff, or a PR.** Read [Code review](references/review.md). Reviews are read-only by default. Lead with supported findings. If the user also requests fixes, preserve evidence of the original problem, fix it, and verify the result.
- **Scientific code.** When implementation or review affects research data, statistical inference, model training or evaluation, spatial analysis, scientific benchmarks, or figure generation, also read [Scientific code review](references/scientific-review.md). Apply only checks relevant to the affected result.
- **Design APIs, change module boundaries, or work on concurrency, services, or performance.** Read the relevant parts of [APIs and systems](references/systems.md).
- **Plan or write PRs, organize tests, configure CI/CD, release, or migrate.** Read the relevant parts of [Collaboration and delivery](references/delivery.md). Distinguish advice, local preparation, and external actions. Stay within the user's authorization.

## Before changing code

1. Check applicable project instructions, contribution rules, similar implementations, callers, and existing tests. Establish the baseline and preserve the user's work. For an isolated snippet, use the supplied context and name assumptions that affect your conclusions.
2. Describe the expected result for one concrete input. Find a nearby case that could expose a wrong implementation. Distinguish omitted, zero, empty, null, and invalid values. Reproduce a bug first when possible. If you cannot run it, trace a verifiable path through the code.
3. Identify what changes, what must stay stable, and which module owns the rule. Reuse existing capabilities. For cross-layer changes, map dependencies, state ownership, and compatibility before editing.

## Check the consequences

P0–P4 describe areas to check. Map findings to the project's severity scale when it has one. Decide whether to block a merge based on actual impact.

- **P0 Correctness.** Validate external inputs at trust boundaries and return actionable errors. Reserve assertions for internal invariants. Catch exceptions narrowly. Distinguish failure, unknown outcomes, and empty results. Check boundaries, concurrency, cancellation, duplicate execution, cleanup, and data consistency. Never hide errors or weaken assertions to make a check pass.
- **P1 Performance.** Separate startup, per-request, and per-iteration costs. Look for synchronization, copies, allocations, repeated I/O, and unbounded growth on hot paths. Support performance claims with comparable measurements. Label unmeasured effects as risks or expectations.
- **P2 Maintainability.** Make the main path read like the steps of the operation. Give each rule one owner and keep special cases close to their implementation. Extract helpers when they remove repeated decisions or isolate complexity. Avoid speculative extension points, one-off forwarding wrappers, and unrelated churn.
- **P3 Clarity.** Name values by purpose and unit. Make boolean conditions easy to read. Specify input and return types. Pass only what is needed, make dependencies explicit, and prefer side-effect-free computation. Cover meaningful branches. Explain hidden constraints and reasons in comments. Remove debugging leftovers, redundant comments, and unnecessary compatibility code introduced by the change.
- **P4 Verification.** Test behavior callers can observe. Start with existing tests and a minimal reproduction. Add regression, integration, end-to-end, or performance checks according to risk. Control inputs, random seeds, and execution order where relevant. State any critical gaps and their consequences.

Treat line limits, underscores, import placement, mandatory `else` branches, and policies for adding test files as repository-specific. Check the rules and automated checks at the revision under review.

## Before handing off

- Read the complete diff and affected call paths. Be able to justify each new dependency, fallback, state mutation, and abstraction. Apply the same scrutiny to generated code.
- Run the smallest check that distinguishes correct from incorrect behavior, then widen coverage by impact. For a fix, aim to show failure before and success after. For a pure refactor, compare outputs and observable side effects. Preserve the user's working tree when checking earlier behavior.
- For implementation work, summarize the behavior change, material tradeoffs, verification performed, and untested risks. Include a working directory and commands when needed to reproduce the result. For reviews, follow the review guide. Keep straightforward answers short.
