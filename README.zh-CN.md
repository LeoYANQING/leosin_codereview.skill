# Engineering 与 Plot

[English](README.md) · 简体中文

仓库包含两个独立的 Codex 技能。可以只安装其中一个，也可以把两个目录并列放在技能目录下。

## 用 `$plot` 绘制科研图表

[`$plot`](plot/SKILL.zh-CN.md) 用于科研绘图、调整样式、多面板排版和导出检查。[柔和色板及来源](plot/references/palette.md)可按需参考，允许根据数据、背景和辨识度调整配色。

将完整的 [plot](plot/) 文件夹复制到 `$CODEX_HOME/skills/`，未设置时使用 `~/.codex/skills/`。复制前先检查是否已有同名目录。[中文指南](plot/SKILL.zh-CN.md)和[英文入口](plot/SKILL.md)共用同一份色板。

```text
$plot 把两张散点图并排排版。即使某个面板缺少一组，也要保持各组颜色一致。按指定宽度检查导出的 PDF。
```

## 用 `$engineering` 开发与评审代码

**`$engineering`** 是一个适用于多种语言和仓库的 Codex 开发与代码评审技能。具体写法遵循当前项目的约定。

写代码时，从调用者能观察到的行为出发，先找边界条件，再用能区分新旧实现的测试验证。评审时默认只读，优先报告可复现、有实际影响的问题，并给出对应的修复和验证方法。

### 安装

在 Codex 中发送下面这条消息。

```text
$skill-installer 请安装 https://github.com/LeoYANQING/leosin_codereview.skill/tree/main/engineering
```

也可以把仓库中的 [engineering](engineering/) 整个目录复制到 `$CODEX_HOME/skills/` 下。若未设置 `CODEX_HOME`，使用 `~/.codex/skills/`。请保留技能目录下的参考文档和界面配置。

**从初版升级时**，先将旧技能目录移出技能搜索路径，再安装 `engineering`，并更新各处 `AGENTS.md` 里的旧调用名和路径，避免重复触发。

### 使用

安装后在新会话中试试以下请求。

```text
$engineering 帮我 review 当前 diff，只读。按影响排序，写出触发条件、后果和验证方法。
```

```text
$engineering 给这个接口加超时参数。兼容老调用方，验证缺省值、显式 0 和负数。
```

```text
$engineering 只读评审这个单细胞基准实验，判断结果能否支持泛化到新供体。请追踪数据划分、预处理和指标汇总。
```

如果希望在一个项目里默认使用它，可以向项目的 `AGENTS.md` 添加一句话。

> 写代码、重构、设计接口和做 Code Review 时，默认使用 `$engineering`，遵循本项目的具体约定。

[英文入口](engineering/SKILL.md)和[中文指南](engineering/SKILL.zh-CN.md)包含相同的工作流程。安装一次即可使用两种语言，各自链接到同语言的参考文档。

### 一段示例评审

假设接口约定 `None` 表示使用默认超时，`0` 表示立即返回。

```python
def resolve_timeout_ms(timeout_ms: int | None) -> int:
    return timeout_ms or 1000
```

> **P0 · 显式零值被覆盖**　`resolve_timeout_ms(0)` 返回 1000，调用者可能额外等待一秒。用 `1000 if timeout_ms is None else timeout_ms` 区分缺省与零值。分别验证 `None`、`0`、`250` 对应 `1000`、`0`、`250`。

如果调用方已经明确禁止零值，应先确认这条路径是否可达。评审结论取决于真实接口约定。

### 检查范围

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
| [中文技能指南](engineering/SKILL.zh-CN.md) | 入口、开发步骤和交付前自查 |
| [评审方法](engineering/references/review.zh-CN.md) | 评审范围、证据要求和反馈格式 |
| [科研代码评审](engineering/references/scientific-review.zh-CN.md) | 数据完整性、信息泄漏、统计有效性、空间正确性、算法与基准比较、科研结果复现 |
| [接口与系统](engineering/references/systems.zh-CN.md) | API 兼容性、并发、性能与机器学习系统 |
| [协作与交付](engineering/references/delivery.zh-CN.md) | 测试、Small PR、Stacked PR、重构和发布 |

`$engineering` 已包含科研代码评审模块。开发自检或评审涉及科研结果时，按改动选择相关检查，区分已确认的缺陷、待验证的问题和投稿材料缺口。

## 致谢与许可

设计参考了赵晨阳的 [Code Review Style Guide](https://github.com/zhaochenyang20/sglang-diffusion-routing/issues/32)、[SGLang 贡献指南](https://docs.sglang.io/docs/developer_guide/contribution_guide)和 [SGLang Omni 的编码规范](https://github.com/sgl-project/sglang-omni/blob/86f0dc6bafbcde4d388cf302cd2eccd8da2ec3b4/.claude/skills/code-review/coding-style.md)。本仓库为社区独立整理的技能。

本项目采用 [MIT 许可证](LICENSE)。
