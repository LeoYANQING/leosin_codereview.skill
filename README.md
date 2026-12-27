# Engineering and Plot

English · [简体中文](README.zh-CN.md)

This repository contains two independent Codex skills. Install either folder on its own or keep both as siblings in your skills directory.

## Scientific plotting with `$plot`

[`$plot`](plot/SKILL.md) creates and restyles scientific figures, arranges panels, and checks exported files. The [soft palette and its source](plot/references/palette.md) are optional. Adjust the colors for the data, background, and readability.

Copy the complete [plot](plot/) folder into `$CODEX_HOME/skills/` or, if unset, `~/.codex/skills/`. Check for an existing `plot` folder before copying. Both [English](plot/SKILL.md) and [Chinese](plot/SKILL.zh-CN.md) guides use the same palette.

```text
$plot Arrange these two scatter plots side by side. Keep the same group colors when one panel lacks a group. Check the exported PDF at the requested width.
```

## Coding and review with `$engineering`

**`$engineering`** is a Codex skill for writing and reviewing code across languages and repositories. It follows the conventions of the project you are working on.

For implementation tasks, it starts with observable behavior, finds edge cases, and checks that the change solves the problem. For review requests, it stays read-only by default and reports concrete findings with a trigger, consequence, proposed fix, and verification step.

### Install

Send this message in Codex.

```text
$skill-installer Install https://github.com/LeoYANQING/leosin_codereview.skill/tree/main/engineering
```

For a manual installation, copy the entire [engineering](engineering/) directory into `$CODEX_HOME/skills/`. If `CODEX_HOME` is unset, use `~/.codex/skills/`. Keep the references and UI metadata with the entry point.

**Upgrading from the original release?** Move the old skill folder out of the skills directory, install `engineering`, and update previous skill names and paths in your `AGENTS.md` files. Keep only one active copy.

### Use it

Try one of these prompts in a new session.

```text
$engineering Review the current diff without editing files. Order findings by impact and include a trigger, consequence, and verification step for each.
```

```text
$engineering Add a timeout to this API. Keep old callers working and cover omitted, zero, and negative values.
```

```text
$engineering Review this single-cell benchmark for generalization to new donors. Trace the split, preprocessing, and metric aggregation. Keep the review read-only.
```

To use the skill by default in a project, add this line to its `AGENTS.md`.

> Use `$engineering` by default for coding, refactoring, API design, and code review. Follow this project's conventions.

The [English entry point](engineering/SKILL.md) contains the complete instructions. The [Chinese guide](engineering/SKILL.zh-CN.md) covers the same workflow. One installation provides both languages. Each guide links to references in its own language.

### Example review

Suppose `None` means “use the default timeout” and `0` means “return immediately.”

```python
def resolve_timeout_ms(timeout_ms: int | None) -> int:
    return timeout_ms or 1000
```

> **P0 · An explicit zero is lost.** `resolve_timeout_ms(0)` returns 1000, allowing the caller to wait up to a second. Use `1000 if timeout_ms is None else timeout_ms`. Verify that `None`, `0`, and `250` resolve to `1000`, `0`, and `250`, respectively.

If callers reject zero, first check whether the example is reachable. The actual API contract determines the finding.

### What the skill checks

| Area | Review question |
| --- | --- |
| P0 Correctness | Could edge cases, exceptions, concurrency, or cleanup change the outcome? |
| P1 Performance | Does the cost occur at startup or on a hot path? Are the measurements comparable? |
| P2 Maintainability | How many modules must change when a single rule changes? |
| P3 Clarity | Can a reader see units, types, ownership, and side effects at the call site? |
| P4 Verification | Which input exposes a faulty implementation? What was actually tested? |

Use these categories to prioritize attention. Assess merge risk by impact and follow the project's severity scale and output format.

| Guide | Scope |
| --- | --- |
| [Skill entry point](engineering/SKILL.md) | Task selection, implementation, and final checks |
| [Code review](engineering/references/review.md) | Scope, evidence, and communicating findings |
| [Scientific code review](engineering/references/scientific-review.md) | Data integrity, leakage, statistical validity, spatial correctness, algorithm and benchmark checks, and reproducibility |
| [APIs and systems](engineering/references/systems.md) | Compatibility, concurrency, performance, and ML systems |
| [Collaboration and delivery](engineering/references/delivery.md) | Testing, small and stacked PRs, refactoring, and releases |

The scientific review module is included with `$engineering`. It applies during implementation and review when the change affects a research result. Use the relevant checks and keep confirmed defects, missing evidence, and submission materials separate.

## Acknowledgments and license

This independent community skill draws on Chenyang Zhao's [Code Review Style Guide](https://github.com/zhaochenyang20/sglang-diffusion-routing/issues/32), the [SGLang contribution guide](https://docs.sglang.io/docs/developer_guide/contribution_guide), and the [SGLang Omni coding style](https://github.com/sgl-project/sglang-omni/blob/86f0dc6bafbcde4d388cf302cd2eccd8da2ec3b4/.claude/skills/code-review/coding-style.md).

Released under the [MIT License](LICENSE).
