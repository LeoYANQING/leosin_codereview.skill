# leosin_codereview.skill

一个面向日常开发与 Code Review 的 Codex 技能，借鉴 SGLang 的工程实践，适用于不同语言和项目。技能名为 `$sglang-engineering`。

写代码时，从调用者能观察到的行为出发，先找边界条件，再用能区分新旧实现的测试验证。评审时默认只读，优先报告可复现、有实际影响的问题，并给出对应的修复和验证方法。

## 一分钟上手

在 Codex 中发送下面这条消息。

```text
$skill-installer 请安装 https://github.com/LeoYANQING/leosin_codereview.skill/tree/main/sglang-engineering
```

也可以把仓库中的 [sglang-engineering](sglang-engineering/) 整个目录复制到 `$CODEX_HOME/skills/` 下。若未设置 `CODEX_HOME`，使用 `~/.codex/skills/`。安装后在新会话中试试以下请求。

```text
$sglang-engineering 帮我 review 当前 diff，只读。按影响排序，写出触发条件、后果和验证方法。
```

```text
$sglang-engineering 给这个接口加超时参数。兼容老调用方，验证缺省值、显式 0 和负数。
```

如果希望在一个项目里默认使用它，可以向项目的 `AGENTS.md` 添加一句话。

> 写代码、重构、设计接口和做 Code Review 时，默认使用 `$sglang-engineering`，遵循本项目的具体约定。

## 一段示例评审

假设接口约定 `None` 表示使用默认超时，`0` 表示立即返回。

```python
def resolve_timeout_ms(timeout_ms: int | None) -> int:
    return timeout_ms or 1000
```

> **P0 · 显式零值被覆盖**　`resolve_timeout_ms(0)` 返回 1000，调用者会多等一秒。用 `1000 if timeout_ms is None else timeout_ms` 区分缺省与零值。分别验证 `None`、`0`、`250` 对应 `1000`、`0`、`250`。

如果调用方已经明确禁止零值，应先确认这条路径是否可达。评审结论取决于真实接口约定。

## 检查范围

| 类别 | 评审问题 |
| --- | --- |
| P0 正确性 | 边界值、异常、并发、资源释放会不会改变结果？ |
| P1 性能 | 成本发生在启动时还是热路径？是否有可比的测量数据？ |
| P2 可维护性 | 一条规则改动时，需要同步修改几个模块？ |
| P3 表达 | 调用点能看出单位、类型、所有权和副作用吗？ |
| P4 验证 | 哪个输入能让错误实现失败？实际验证了哪些路径？ |

这些类别帮助安排检查顺序。合并风险根据具体影响判断，优先采用项目已有的分级和输出格式。

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](sglang-engineering/SKILL.md) | 入口、开发步骤和交付前自查 |
| [评审方法](sglang-engineering/references/review.md) | 评审范围、证据要求和反馈格式 |
| [接口与系统](sglang-engineering/references/systems.md) | API 兼容性、并发、性能与机器学习系统 |
| [协作与交付](sglang-engineering/references/delivery.md) | 测试、Small PR、Stacked PR、重构和发布 |

## 致谢与许可

设计参考了赵晨阳的 [Code Review Style Guide](https://github.com/zhaochenyang20/sglang-diffusion-routing/issues/32)、[SGLang 贡献指南](https://docs.sglang.io/docs/developer_guide/contribution_guide)和 [SGLang Omni 的编码规范](https://github.com/sgl-project/sglang-omni/blob/86f0dc6bafbcde4d388cf302cd2eccd8da2ec3b4/.claude/skills/code-review/coding-style.md)。本仓库为社区独立整理的技能。

本项目采用 [MIT 许可证](LICENSE)。
