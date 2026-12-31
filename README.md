# Deliberation

Deliberation 是一个运行在 OpenCode 上的多模型决策讨论项目。它通过独立主持人、多个模型参与者和独立复核者，按改造后的六顶思考帽流程挖掘候选方案、检验证据与风险，并输出技术报告和大白话说明。

本目录只维护纯 Skill + OpenCode agents 工作流。通过讨论产生的原始过程文件不属于项目源代码，也不纳入 Git 管理。

## 项目范围

- 使用 OpenCode 主会话和 subagent 子会话运行讨论；
- 持续改进需求澄清、独立提案、交叉检验、原文留痕、独立复核和 Human 反馈；
- 不包含其他宿主、界面或外部程序开发计划。

## 运行前提

- 已安装 OpenCode。当前验证版本为 v2.7.0。
- 已配置可实际调用的模型提供商和凭据。
- `agents/*.md` 中的模型 ID 在当前 OpenCode 环境中可用。
- 如果其他环境的提供商或模型 ID 不同，应调整 `agents/*.md` 中的模型配置，而不是照抄本机设置。

## 目录

```text
Deliberation/
├── multi-agent-deliberation/   # Skill 源文件
├── agents/                     # 主持人、参与者和复核者定义
└── discussions/                # 各次讨论的过程产出，不纳入 Git
```

## 岗位与 Agent

| 岗位 | Agent |
|---|---|
| 主持人 | `deliberation-chair` |
| 参与者 A | `deliberator-a` |
| 参与者 B | `deliberator-b` |
| 参与者 C | `deliberator-c` |
| 参与者 D | `deliberator-d` |
| 复核者 | `deliberation-reviewer` |

公开的 `agents/*.md` 是配置模板，模型使用 `YOUR_PROVIDER/YOUR_MODEL` 占位，讨论写入根目录使用 `YOUR_DISCUSSION_ROOT` 占位，项目根目录使用 `YOUR_DELIBERATION_PROJECT_ROOT` 占位。部署前必须替换为本机实际值；真实模型映射和本地权限配置可放在 `local/agents/`，该目录不会纳入 Git。实际可用性以当前 OpenCode 环境为准。

参与者与复核者亲自写各自的讨论文件，但只能编辑 `discussions/**` 中本次指派的文件；业务代码和其他目录禁止编辑；shell 采用默认询问、只读 Git 命令允许、危险命令拒绝的分级权限，继续派发 subagent 禁用。主持人不得代写或转写，只负责核验文件与流程。

## 手动部署

项目目录是唯一编辑源。修改项目文件后，由用户手动复制到 OpenCode 运行目录；维护流程不自动同步或覆盖运行配置。

| 项目源文件 | OpenCode 运行位置 |
|---|---|
| `multi-agent-deliberation/SKILL.md` | `~/.agents/skills/multi-agent-deliberation/SKILL.md` |
| `agents/*.md` | `~/.config/opencode/agents/` |

本机实际使用时可从 `local/agents/` 复制已替换好的配置。使用公开模板部署前，必须先替换所有 `YOUR_PROVIDER/YOUR_MODEL`、`YOUR_DISCUSSION_ROOT` 和 `YOUR_DELIBERATION_PROJECT_ROOT` 占位符；未替换的配置不得直接启动讨论。

部署后在 OpenCode Desktop 选择 `deliberation-chair`，输入 `@multi-agent-deliberation` 和讨论需求。CLI 可使用：

```bash
opencode run --agent deliberation-chair
```

完整流程的调用次数记入 manifest，仅作成本参考（四位参与者时预计约 25 次），不是硬上限；只有异常扩张（多次重试、新增重大路线、追加阶段、followup、恢复旧讨论）才需 Human 批准。启动完整讨论前可确认模型与成本（详见 `SKILL.md`）。

## 每次讨论的产出

每次决策使用独立目录：

```text
discussions/<YYYYMMDD>-<主题>-<目标>/
```

同一决策可以跨会话续作，新会话不等于新决策。历史原文不覆盖，追加讨论放在该决策目录的 `followups/` 下。

讨论目录保存初始材料、原始回答、阶段索引、Human 发言、候选方案、技术报告、白话说明和工作流复盘。它们是讨论产物，不是 Deliberation 项目源代码。

## Git 管理边界

纳入 Git：

- `multi-agent-deliberation/`
- `agents/`
- 明确选择的项目文档

不纳入 Git：

- `discussions/` 下的原始讨论过程；
- WorkBuddy 或 OpenCode 的会话与导出；
- manifest、Human 发言、重试记录和工具日志；
- 任何会话数据库或凭据。

如果以后需要版本化某次最终决策报告，应单独选择沉淀方式，不默认提交整段讨论。

## 文本与路径

项目文档使用中文与英文混合书写，技术标识和模型 ID 使用英文，讨论目录可使用有意义的中文主题与目标。统一使用 UTF-8，避免特殊字符和过长路径。

## 社区贡献方向

本项目作为独立的 OpenCode 社区 Skill 与 agents 项目维护。公开前应移除个人路径、专用提供商配置和本机凭据，并补充通用文档与测试。
