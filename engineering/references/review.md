# Code review

English · [简体中文](review.zh-CN.md)

When a change can affect a scientific result or its reproducibility, use [Scientific code review](scientific-review.md) alongside the four aspects below. Include the affected claim and the smallest check that could refute it.

## Examine four aspects

1. **Motivation and technical context.** Establish scope, baseline, and intended behavior. Compare a PR with its target branch and a stacked PR with its immediate parent. In a working tree, include relevant staged, unstaged, and new files. Read call sites and downstream consumers to see whether an existing mechanism already meets the need.
2. **Quality and correctness.** Walk through changed code and trace success, error, cancellation, and cleanup paths. Apply P0–P4 from the main guide. Check whether upstream validation, locking, or lifecycle guarantees rule out a suspected issue. Combine symptoms with a shared root cause into one finding.
3. **Completeness.** Work backward from the user-visible result. Check old and new entry points, default behavior, and optional backends. Ask whether tests would catch the opposite outcome. For a PR, distinguish problems it introduces or exposes from unrelated existing defects. A whole-module review can include pre-existing issues.
4. **Rationale.** Look for ineffective fallbacks, unnecessary wrappers, generic implementations that violate local constraints, inconsistent copy-pasted branches, distracting comments, and false success paths. Report demonstrated effects. Style alone cannot establish AI authorship. If the user asks about AI assistance, identify decisions that lack explanation or verification.

## Decide what to report

- Confirm a defect only when you can show a reachable input, triggering sequence, or specific contract violation and its consequences. Label static reasoning when you did not run the code. A style preference or the absence of a new test file alone is insufficient evidence.
- Prioritize wrong results, data loss, reliability regressions, and performance regressions. If a conclusion depends on missing information, name the condition and the shortest way to verify it. Leave categories empty when there is no finding.
- For a strict style review, separate improvements grounded in an explicit rule from optional suggestions. Distinguish merge blockers from nonblocking findings. Use the requested severity scale and output format.

## Present the review

Lead with findings ordered by impact. For each one, give the narrowest real location (file and line, function, or snippet), trigger, consequence, proposed fix, and verification in a short paragraph. Optional labels include `[P0-BLOCKER]`, `[P1-PERF]`, `[P2-MAINTAIN]`, `[P3-STYLE]`, and `[P4-PROCESS]`. Reserve BLOCKER for issues that actually block a merge. Honor any format specified by the user or tool.

> **[P0-BLOCKER] An explicit zero falls back to the legacy limit.** In `effective_max_tokens`, if zero is valid, `new_limit or old_limit` resolves `(0, 5)` to 5 and permits extra generation. Fall back only when the new limit is `None`. Verify that length validation and generation use the same result.

This example assumes that zero is valid and can reach the expression. If the input layer rejects zero, reassess the finding.

After findings, briefly state whether the goal was met, what you checked, and what remains uncertain. For a clean review, say “I found no concrete issues in the reviewed scope,” identify supporting paths or tests, and note any coverage gaps. For a review-only request, leave files untouched and do not post comments or approve the PR.
