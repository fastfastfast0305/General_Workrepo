# Work Manual

把工作要求说清、把来源留住、把结果验回来的 **Codex Agent Skill**。

它整理自一份中文《ChatGPT 工作手册》：不是让 AI “自由发挥”，而是教它在真实办公任务里先弄清交付物，再基于允许使用的原始材料产出结果，并把每一个负责人、期限、金额和结论对回原文。适合需要“靠谱、可核对、不会乱改原件”的个人和办公场景。

## 第一次用？先安装，再试一次

打开 Codex 的聊天框，复制第 1 步的文字发出去。等它确认安装完成，再发第 2 步。全程不用打开终端，也不用上传公司文件。

### 1. 请 Codex 安装

```text
$skill-installer 请帮我安装下面的 work-manual 办公技能，供我在这台电脑的不同项目里使用。
https://github.com/fastfastfast0305/General_Workrepo/tree/main/skills/work-manual

如果已经装过 work-manual，请保留现有版本，检查它是否可用，不要删除或覆盖。
安装后请检查 SKILL.md 和它引用的文件是否齐全，告诉我安装位置和检查结果。
如果安装失败，请说清楚卡在哪一步。
```

### 2. 用三条虚构记录试一下

```text
$work-manual 请先读取这个技能里的待办整理规则，再把下面三条记录做成待办表。
如果无法加载技能，请告诉我，不要跳过这一步。
表格列出事项、负责人、期限和原句编号。只在聊天里展示，不发消息。

M01 小许周四前向供应商确认电源板能否在下周二到货。
M02 外箱需要补印批次号，负责人和交付时间还没定。
M03 小许周四前向供应商确认电源板能否在下周二到货。
```

**对照下面两行检查结果。** 特别注意，小许要在周四前问清楚交期，供应商还没有承诺下周二到货。

| 事项 | 负责人 | 期限 | 原句编号 |
|---|---|---|---|
| 向供应商确认电源板下周二能否到货 | 小许 | 周四前 | M01、M03 |
| 给外箱补印批次号 | 待确认 | 待确认 | M02 |

如果找不到 `$work-manual`，先重启 Codex，再在新对话里输入 `$` 查找 `work-manual`。仍然找不到时，把下面这句话发给 Codex。

```text
请检查 work-manual 实际装到了哪里，当前 Codex 能否找到并读取它。
如果有问题，请告诉我具体原因和解决办法，先保留现有文件。
```

### 3. 以后直接说要做什么

在同一台电脑的同一个 Codex 环境里，不用每次都安装。换到自己的工作时，先附上公司允许使用的材料，或在 Codex 中选好工作目录，再发一句具体要求。例如，附上订单表后可以这样说。

```text
$work-manual 帮我检查这份订单表，列出疑似重复的订单、所在工作表和行号。
分别算出原始总数量和假设每组重复订单只保留一条时的总数量。结果另存为新的 Excel，保留原件。
重新打开结果核对数字，告诉我文件在哪、哪些记录需要我确认。
```

要求生成文件时，技能会在授权范围内直接处理并复核。某一行缺少负责人，先标“待确认”，其余行照常整理。如果两份文件都可能是基准，会先问清用哪一份再做比较。

### 4. 想跟着学，还是想让 Codex 直接做？

不用切换设置。拿同一份订单表举例，换一句话就能改变它的做法。

| 想要的结果 | 直接发给 Codex |
|---|---|
| 教学 | `$work-manual 教我怎么找重复订单，用三行虚构数据带我练，等我做完第一步再继续。` |
| 执行 | `$work-manual 帮我把疑似重复订单整理到一份新表，附上原始行号。` |
| 审核 | `$work-manual 对照原表检查这份结果，指出漏掉或误判的行，只看不改。` |

审核后想要修正版，可以接着说“把刚才核实的问题改好，另存一份，列出改动”。不确定的记录仍然保留给你确认。

### 5. 需要告诉它用什么工具吗？

一般只要说清楚用哪些资料、想拿到什么、有哪些限制。例如“只用这三份报价，不联网，按型号汇总到一个新的 Excel，税率不明的单列”。

技能会根据当前环境[选择工具](skills/work-manual/references/tool-selection.md)。它可以用表格工具处理工作簿，用 Python 批量核算，或在你允许的范围内用浏览器查官网。实际能用哪些取决于你的客户端和权限。比如只能在聊天里给表格时，它会说明还没有生成 Excel 文件。

## 它解决什么问题

- **需求太模糊**：把“整理一下”补成读者、交付物、格式、关键事实和验收标准。
- **AI 爱脑补**：缺负责人、期限或金额时写“待确认”，保留“能否”“计划”等限定词，不把“去确认交期”写成“已承诺到货”。
- **结果不敢用**：交付后重新打开文件，核对总数、编号、字段和原句去向，不靠一句“已完成”结案。
- **怕它乱动东西**：输入默认只读，结果另存，重名时加序号；邮件和消息只给草稿，不发送。
- **容易忘**：不止给答案，也提供可复制的话术、两组验收练习和一份人能看懂的工作手册。

## 其他安装方式

如果已经按上面的步骤装好了，可以跳过这一节。手动安装前，先从 GitHub 下载并解压仓库，确认 `skills/work-manual/` 里有 `SKILL.md`、`agents/` 和 `references/`。请复制整个 `work-manual` 文件夹。

- **在多个项目中使用**，复制到用户目录的 `.agents/skills/` 下。Windows 可以在文件资源管理器中打开 `%USERPROFILE%`，macOS 和 Linux 的用户目录是 `~`。
- **只在一个项目中使用**，复制到该项目根目录下的 `.agents/skills/`。

目标目录不存在时可以新建。如果已经有同名技能，保留原目录，先检查能否直接使用。复制后确认路径以 `.agents/skills/work-manual/SKILL.md` 结尾，避免多套一层文件夹。

## 更多使用示例

在聊天框里输入 `$work-manual`，接着说你要做什么。想确保使用这套规则时，建议每次都点名。

| 你想做什么 | 可以直接说 |
|---|---|
| 练习从记录里提取待办 | 用 `$work-manual` 整理这份交接班记录，重复的逐字记录合并并保留全部编号，已完成项单列。 |
| 写一封不越权的邮件 | 用 `$work-manual` 给供应商写封询期邮件，只问下周能否到货、赶不上最早哪天，只给草稿，不承诺交期，不发送。 |
| 核对 AI 的总结 | 按工作手册检查这份回答：哪些是原文事实，哪些是推测，哪些还必须问人？逐条给出原句依据。 |
| 设计可复用流程 | 我每周要做这份周报。请挑一个出错后容易恢复的步骤，先用虚构材料试跑，给我验收标准和仍需我决定的环节。 |

更完整的方法、例子和交付前检查清单，见 [`references/handbook.md`](skills/work-manual/references/handbook.md)；可直接抄的提示词见 [`references/prompt-templates.md`](skills/work-manual/references/prompt-templates.md)。

## 它不会做什么

这是一个**指令型技能**，不会新增系统权限，也不会绕过 Codex 的沙箱和审批：

- 不会代你发送邮件、群消息、提交表单、付款、签字或授权；
- 不会索取或代替你输入密码、短信验证码、银行卡信息；
- 不会默认删除、覆盖或移动原件；
- 没有相应工具或权限时，不会假装生成了文件或执行过检查。

技能价值在于让模型按更可靠的流程工作；涉及真实账户、付款和对外发送，仍由你本人确认和操作。

## 仓库结构

```text
General_Workrepo/
├── README.md
├── LICENSE
├── .gitignore
├── tests/                           # 维护者用的验收场景，无需安装
└── skills/
    └── work-manual/
        ├── SKILL.md                    # Codex 触发后加载的执行规则
        ├── agents/
        │   └── openai.yaml             # Codex UI 中的名称、简介和默认提示
        └── references/                 # 仅按需读取，避免撑大上下文
            ├── handbook.md             # 人机共读的工作手册：为什么、例子、验收清单
            ├── prompt-templates.md     # 可复制的话术和追问模板
            ├── tool-selection.md       # 工具选择、组合和受限时的替代做法
            └── weekly-actions.md       # 待办规则、A/B 两组练习和常见错误
```

它按 Codex Skill 的方式组织：`SKILL.md` 只保留触发后必须知道的执行规则，详细解释和示例放进 `references/`，用“何时读取”的表格连接。项目里始终生效的背景和约定应写进 `AGENTS.md`；需要按需加载的多步做法才放进 Skill。

更新技能后，可按[验收场景](tests/acceptance.md)检查实际行为。

## 来源与许可

本仓库是对一份中文《ChatGPT 工作手册》的 Agent Skill 化整理与改写，保留了其中的方法、示例和原则；原稿权利归原作者。改编部分以 [MIT License](LICENSE) 发布。

相关文档：[OpenAI Codex Agent Skills](https://developers.openai.com/codex/skills)、[openai/skills](https://github.com/openai/skills)。

---

### English quickstart

**Work Manual** is a Codex Agent Skill for source-grounded office work: it turns vague requests into verifiable deliverables, keeps missing facts as “待确认” (to be confirmed), protects original files, and stops before sending or other external actions.

Install it from Codex:

```text
$skill-installer install https://github.com/fastfastfast0305/General_Workrepo/tree/main/skills/work-manual
```

Then invoke it explicitly with `$work-manual`, or describe your task and let Codex load the skill by its description. The agent instructions and human-readable workbook are primarily in Chinese, matching the source material.
