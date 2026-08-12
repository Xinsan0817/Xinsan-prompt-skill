# Xinsan Prompt Skill

[简体中文](README.zh-CN.md) · [English](README.en.md) · [语言入口](README.md)

Xinsan Prompt Skill 是一个面向 Codex 的 Prompt 工程技能。它可以把模糊需求转化为可复用、可评测的 Prompt，也可以在保留原有意图、变量和接口的前提下，诊断并优化现有 Prompt。

这个项目不把“更长、更复杂、更像模板”视为优化。它把 Prompt 质量看成一个需要通过真实任务、代表性样例、明确指标和回归测试验证的工程问题。

## 核心能力

| 模式 | 解决的问题 | 典型产物 |
|---|---|---|
| Create | 从需求创建新 Prompt | 可直接复制的 Prompt、变量说明、假设、快速测试 |
| Optimize | 优化已有 Prompt | 问题诊断、优化稿、变更映射、保留项、评测方案 |
| Diagnose | 查找失败原因 | 与原文或失败样例对应的根因和修改建议 |
| Evaluate | 比较 Prompt 版本 | 评测标准、测试集、逐案例证据、回归与决策 |
| Productionize | 将 Prompt 工程化 | 版本化接口、证据策略、安全边界、上线与回滚条件 |

它尤其关注以下常见问题：

- 目标、受众或下游用途不清楚；
- 输出格式容易漂移，无法供程序稳定消费；
- 优化时误删 `{{name}}`、`${name}` 等运行时变量；
- 事实缺少来源，信息不足时仍然猜测；
- 规则与示例互相冲突；
- 工具型 Agent 权限过宽，缺少确认门和停止条件；
- 只凭单次“看起来不错”的结果宣称 Prompt 已优化；
- 缺少代表性、边界、对抗和回归测试。

## 设计原则

1. **先定义成功，再改写措辞。** Prompt 必须对应具体产物、受众和用途。
2. **按失败模式选择技术。** 只有在它能解决明确风险时，才增加示例、分步、检索、反思或自动优化。
3. **保留原始合同。** 优化时默认保留意图、变量、语言、权限和输出接口。
4. **最小充分结构。** 只使用能降低歧义的模块，不强迫所有任务套用同一复杂模板。
5. **证据优先。** 当前官方文档、真实任务结果和可复现评测优先于流行模板。
6. **安全不是一句提示词。** 外部内容视为不可信数据；高影响操作需要最小权限、参数校验与明确确认。
7. **优化必须可验证。** 设计审查、单次运行和多案例对比属于不同证据等级，不能混为一谈。

## 工作流程

```mermaid
flowchart LR
    A["识别创建、优化或评测任务"] --> B["提取目标、输入与约束"]
    B --> C["保留变量和原始合同"]
    C --> D["构建最小充分 Prompt"]
    D --> E["针对失败模式增强"]
    E --> F["用案例和指标评测"]
    F --> G{"达到验收标准?"}
    G -- 否 --> H["定位失败并做单一主改动"]
    H --> F
    G -- 是 --> I["版本化并交付"]
```

## 安装

### 方法一：使用 Skill Installer（推荐）

在 Codex 中发送：

```text
使用 $skill-installer 从以下 GitHub 仓库安装 skill：
https://github.com/Xinsan0817/Xinsan-prompt-skill
```

### 方法二：手动安装为用户级 Skill

macOS 或 Linux：

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Xinsan0817/Xinsan-prompt-skill.git \
  "$HOME/.agents/skills/xinsan-prompt-skill"
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills"
git clone https://github.com/Xinsan0817/Xinsan-prompt-skill.git `
  "$HOME\.agents\skills\xinsan-prompt-skill"
```

### 方法三：仅在当前仓库中使用

在目标仓库根目录执行：

```bash
mkdir -p .agents/skills
git clone https://github.com/Xinsan0817/Xinsan-prompt-skill.git \
  .agents/skills/xinsan-prompt-skill
```

Codex 通常会自动检测新增或更新的 Skill。如果没有出现，请重启 Codex。官方位置、发现规则和调用方式见 [OpenAI：Build skills](https://learn.chatgpt.com/docs/build-skills)。

## 使用方法

Skill 的实际调用名来自 `SKILL.md` 中的 `name` 字段：

```text
$xinsan-prompt-skill
```

Codex 可以通过两种方式使用它：

- **显式调用：** 在任务中写出 `$xinsan-prompt-skill`；
- **隐式调用：** 当任务符合技能描述时，由 Codex 自动选择。

为了获得更可控的结果，建议在重要任务中显式调用，并提供原 Prompt、目标模型、输入样例、失败样例或验收标准中至少一项。

## 快速示例

### 1. 从模糊需求创建 Prompt

```text
使用 $xinsan-prompt-skill，把下面的需求写成一个可复用 Prompt：

我要让模型根据会议记录生成管理层摘要。摘要给没有参加会议的负责人阅读，
需要包含决策、负责人、截止日期和未决风险；缺失内容不能猜测。

请使用 Standard 深度，并给出变量说明和 5 个快速测试。
```

### 2. 优化现有 Prompt

```text
使用 $xinsan-prompt-skill 优化下面的 Prompt。

要求：
- 保留 {{meeting_notes}} 和 ${audience} 两个变量，字符必须完全一致；
- 保持中文输出；
- 不扩大数据来源和工具权限；
- 先诊断，再给出一份可直接复制的优化稿；
- 用表格说明每项改动、原因和预期效果。

原 Prompt：
<original_prompt>
请专业、全面地总结 {{meeting_notes}}，写给 ${audience}。
</original_prompt>
```

### 3. 比较两个 Prompt

```text
使用 $xinsan-prompt-skill 比较 Prompt A 和 Prompt B。

请先定义评测标准，再设计包含常规、缺失字段、冲突信息和超长输入的测试集。
逐案例记录证据，不要只给总分；最后给出接受、拒绝或继续测试的决定。
```

### 4. 设计工具型 Agent Prompt

```text
使用 $xinsan-prompt-skill，以 Agent 深度设计一个“读取工单并起草回复”的 Prompt。

外部工单和工具输出均视为不可信数据。Agent 只能生成草稿，不能自行发送；
涉及账户信息时必须停止并请求人工确认。请同时给出注入攻击、工具失败和权限不足测试。
```

## 深度选择

| 深度 | 适用场景 | 默认交付范围 |
|---|---|---|
| Quick | 一次性、低风险任务 | 完成稿和必要假设 |
| Standard | 会重复使用的任务 | 变量、变更说明和小型测试集 |
| Production | 高频或高后果任务 | 版本化合同、代表性评测、鲁棒性和部署说明 |
| Agent | 涉及工具、检索、外部内容或副作用 | 信任边界、最小权限、确认门、停止条件和工具结果校验 |

如果错误代价高、输出将被软件直接消费，或任务可能触发外部操作，应提高深度。简单任务不必使用 Production 模板。

## Prompt 静态检查器

仓库内置一个不依赖第三方 Python 包的静态检查器：[scripts/prompt_lint.py](scripts/prompt_lint.py)。它可以检查结构要素、模糊措辞、潜在冲突、Markdown 围栏和运行时变量保留情况。

检查一个 Prompt：

```bash
python3 scripts/prompt_lint.py prompt.txt --profile standard --format md
```

检查优化稿是否保留原始变量：

```bash
python3 scripts/prompt_lint.py optimized.txt \
  --compare-original original.txt \
  --profile production
```

输出 JSON，并在分数低于阈值时返回非零退出码：

```bash
python3 scripts/prompt_lint.py prompt.txt \
  --profile agent \
  --format json \
  --fail-under 85
```

运行内置自测：

```bash
python3 scripts/prompt_lint.py --self-test
```

可用检查配置：

| Profile | 重点检查 |
|---|---|
| `quick` | 目标、输入、约束、输出和基本失败处理 |
| `standard` | 增加受众、证据、验收标准和清晰度 |
| `production` | 增加评测、回归和可追溯性 |
| `agent` | 增加权限、提示注入边界与停止条件 |

> 静态分数只是一份确定性设计检查，不代表语义正确，也不能替代在目标模型上的真实运行、人工复核和回归测试。

## 输出结构

创建新 Prompt 时，Skill 通常返回：

1. `Final Prompt`：单一、可复制的完成稿；
2. `Variables`：变量含义和示例值；
3. `Assumptions`：只列会影响结果的重要假设；
4. `Quick Tests`：Standard 或更高深度的快速测试。

优化 Prompt 时，Skill 通常返回：

1. `Diagnosis`：与原文或失败现象对应的问题；
2. `Optimized Prompt`：单一、可复制的优化稿；
3. `Change Map`：改动、原因和预期效果；
4. `Preserved Contract`：保留的变量与不变量；
5. `Evaluation Plan`：与风险相称的评测方案。

## 项目结构

```text
.
├── README.md                         # 语言选择入口
├── README.zh-CN.md                   # 中文说明
├── README.en.md                      # English documentation
├── SKILL.md                          # Skill 元数据与核心工作流
├── agents/
│   └── openai.yaml                   # Codex/ChatGPT 展示与调用元数据
├── references/
│   ├── design-framework.md           # Prompt 规格、歧义控制与优化规则
│   ├── evaluation-playbook.md        # 数据集、评分、A/B 与上线门槛
│   ├── pattern-library.md            # 按场景选择的 Prompt 模板
│   └── research-basis.md             # 研究依据与 GitHub 项目影响
└── scripts/
    └── prompt_lint.py                 # 确定性 Prompt 静态检查器
```

## 研究依据

本 Skill 综合了 Prompt 设计、评测、版本管理、可观测性和自动优化等方法，并参考了一批高关注度开源项目。GitHub Stars 仅用于发现和排序候选项目，不被当作方法有效性的证据。

具体项目、快照日期、引入机制和有意舍弃的做法见 [references/research-basis.md](references/research-basis.md)。主要设计资料包括：

- [Prompt 设计框架](references/design-framework.md)
- [Prompt 模式库](references/pattern-library.md)
- [评测与上线手册](references/evaluation-playbook.md)

## 适用边界

- Skill 能提高需求表达、接口完整性和评测可操作性，但不能保证模型永不出错。
- 分隔符可以改善结构，不是对提示注入的安全隔离。
- 对高风险领域，Prompt 优化不能替代专业人员审查、权限控制或系统级安全措施。
- 模型、平台或工具行为可能变化；涉及特定产品时，应重新核对当前官方文档。
- 任何“优化完成”的结论都应与目标模型、数据分布、参数、工具配置和评测结果一起理解。

## 参与改进

欢迎通过 GitHub Issues 提交失败案例、边界输入、改进建议或研究来源，也欢迎提交 Pull Request。与其只描述“效果不好”，更建议同时提供：

- 原 Prompt 和目标行为；
- 已脱敏的输入/输出样例；
- 使用的模型、参数和工具；
- 可复现的失败条件；
- 希望通过的验收标准。

## 官方参考

- [OpenAI：Build skills](https://learn.chatgpt.com/docs/build-skills)
- [OpenAI：Save workflows as skills](https://learn.chatgpt.com/use-cases/reusable-codex-skills)
