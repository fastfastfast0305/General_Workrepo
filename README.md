# Work Manual

把工作要求说清、把来源留住、把结果验回来的 **Codex Agent Skill**。

它整理自一份中文《ChatGPT 工作手册》：不是让 AI “自由发挥”，而是教它在真实办公任务里先弄清交付物，再基于允许使用的原始材料产出结果，并把每一个负责人、期限、金额和结论对回原文。适合需要“靠谱、可核对、不会乱改原件”的个人和办公场景。

## 它解决什么问题

- **需求太模糊**：把“整理一下”补成读者、交付物、格式、关键事实和验收标准。
- **AI 爱脑补**：缺负责人、期限或金额时写“待确认”，保留“能否”“计划”等限定词，不把“去确认交期”写成“已承诺到货”。
- **结果不敢用**：交付后重新打开文件，核对总数、编号、字段和原句去向，不靠一句“已完成”结案。
- **怕它乱动东西**：默认只读、不覆盖原件、输出写到新目录；邮件和消息只给草稿，不发送。
- **容易忘**：不止给答案，也提供可复制的话术、两组验收练习和一份人能看懂的工作手册。

## 安装

### 方法一：用 Codex 的 `$skill-installer`（推荐）

在 Codex 里发送：

```text
$skill-installer install https://github.com/fastfastfast0305/General_Workrepo/tree/main/skills/work-manual
```

安装完成后，下一轮对话即可使用。若没有立即出现，重启 Codex 或按当前版本的提示重新加载技能。

### 方法二：手动安装到用户级

先克隆仓库，再把技能目录复制到 Codex 的用户技能目录。下面的命令使用默认的 `~/.codex/skills`；如果你设置了 `CODEX_HOME`，请把 `.codex` 换成你的实际目录。

**Windows PowerShell**

```powershell
git clone https://github.com/fastfastfast0305/General_Workrepo.git
New-Item -ItemType Directory -Force "$HOME\.codex\skills" | Out-Null
$dest = "$HOME\.codex\skills\work-manual"
if (Test-Path $dest) { Remove-Item -Recurse -Force $dest }
Copy-Item -Recurse ".\General_Workrepo\skills\work-manual" $dest
```

**macOS / Linux**

```bash
git clone https://github.com/fastfastfast0305/General_Workrepo.git
mkdir -p "$HOME/.codex/skills"
rm -rf "$HOME/.codex/skills/work-manual"
cp -R ./General_Workrepo/skills/work-manual "$HOME/.codex/skills/"
```

### 方法三：只给某个项目用

把技能目录复制到项目根目录下的 `.agents/skills/`：

```bash
mkdir -p .agents/skills
cp -R /path/to/General_Workrepo/skills/work-manual .agents/skills/
```

Codex 会从当前目录向上查找项目里的 `.agents/skills`。更新时用新版本替换该目录即可。

## 使用

安装后可以显式点名：

```text
$work-manual 把下面三条记录整理成待办表，列出事项、负责人、期限和原句编号；没写的填“待确认”，不要替大家定日期，也不要发送。
```

也可以直接描述任务，让 Codex 根据技能描述按需加载。几个常见例子：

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
└── skills/
    └── work-manual/
        ├── SKILL.md                    # Codex 触发后加载的执行规则
        ├── agents/
        │   └── openai.yaml             # Codex UI 中的名称、简介和默认提示
        └── references/                 # 仅按需读取，避免撑大上下文
            ├── handbook.md             # 人机共读的工作手册：为什么、例子、验收清单
            ├── prompt-templates.md     # 可复制的话术和追问模板
            └── weekly-actions.md       # 待办规则、A/B 两组练习和常见错误
```

它按 Codex Skill 的方式组织：`SKILL.md` 只保留触发后必须知道的执行规则，详细解释和示例放进 `references/`，用“何时读取”的表格连接。项目里始终生效的背景和约定应写进 `AGENTS.md`；需要按需加载的多步做法才放进 Skill。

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
