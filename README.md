# agent-orchestra-skills · 多模型协作技能包

**同时用多个 AI 模型干活时，怎么分工、怎么传话、怎么验收，才不乱、不烧冤枉额度、不被「看起来完成了」骗过去。**

这是一套给 AI 编程助手用的流程技能（Agent Skills）：一个指挥方居中拆任务、派活、接力、验收，人只做拍板，不在模型之间人肉转述。适用于支持 `SKILL.md` 技能格式的工具，例如 Claude Code、Codex、Gemini CLI 等。每个技能都是一个独立文件夹，只有一份 `SKILL.md`，没有代码依赖，复制进去就能用，也可以只挑需要的装。

## 架构一览

```mermaid
flowchart LR
    U["人<br/>定范围 · 定预算 · 拍板"] --> C["指挥方<br/>拆任务 · 派活 · 接力 · 验收"]
    C -->|task.md 任务书| P["规划车道<br/>plan-out.md"]
    C -->|task.md + 规划产出| B["施工车道<br/>build-out.md"]
    C -->|施工产出 + 验收标准| R["独立复核车道<br/>review-out.md"]
    P --> C
    B --> C
    R --> C
    C -->|核心结果走通才交付| U
    C -.->|长任务桌面会话| F["文件桥<br/>report.md / instruction.md"]
    F -.-> C
```

三条铁律：**复核的人不能是施工的人**；**交接靠文件不靠转述**（每份文件带时间和状态行）；**验收看核心结果，不看功能清单**。

## 和手动转述的区别

| | 手动在模型之间复制粘贴 | agent-orchestra |
|---|---|---|
| 传话 | 人肉转述，长报告越传越丢 | 任务书/产出文件/文件桥，带时间与状态行，可核对可续跑 |
| 分工 | 谁顺手谁干，施工自己验自己 | 规划/施工/独立复核分车道，复核者不是施工者 |
| 额度 | 烧穿了才发现 | 派活前查各通道额度与重置时间，日志出现终止信号即按停工处理 |
| 进度判断 | 看进程还活着、听一句「在跑」 | 看日志尾和产出文件是否真的落地、长大 |
| 验收 | 功能清单打勾就算交付 | 分「已建成 / 用户够得着 / 已在目标环境验证」，只有最后一级算交付 |
| 并行 | 几个会话互相等、重复干 | 独立任务并行开车道，只为具名冲突排队 |

## 包含的技能

| 技能 | 解决什么问题 |
|---|---|
| [multi-model-orchestra](skills/multi-model-orchestra/SKILL.md)（主打） | 多模型居中指挥的框架：分工、文件桥协议、并行车道、额度与日志盯守原则、按核心结果验收 |
| [git-push-secret-scan](skills/git-push-secret-scan/SKILL.md) | 推送前密钥扫描闸门：只报形态和数量、命中就停推、自动同步也要过闸 |
| [auth-gated-scheduled-watches](skills/auth-gated-scheduled-watches/SKILL.md) | 需要登录的定时盯守：触发检查与受限动作分离、要本人操作就暂停、限速就停 |
| [layered-large-document](skills/layered-large-document/SKILL.md) | 大文档分层施工：总纲→大纲→目录→标题骨架→逐节落盘，每层确认再进下一层 |
| [rendered-artifact-visual-check](skills/rendered-artifact-visual-check/SKILL.md) | 交付前看成品：打开渲染后的文件逐页抽查，空内容、黑块、错位直接判不合格 |

## 三步上手

1. **装技能**：克隆或下载本仓库，把需要的技能文件夹复制到你的助手技能目录，例如 `cp -r skills/multi-model-orchestra ~/.claude/skills/`（其他工具放它自己的 skills 目录，目录名与 `SKILL.md` 里的 `name` 保持一致）。
2. **建任务文件夹**：复制 [examples/task-folder](examples/task-folder/) 模板，先在 `task.md` 里写清目的、范围、验收标准（用户真正要走通的结果）和停点，再派活。
3. **新开会话开工**：让助手重新加载技能，之后它会按触发条件自动采用，你也可以直接点名让它用某个技能。

## 一个虚构示例

> 以下为虚构场景，仅演示流程，不是真实用户案例。

任务：给一个内部小工具加「导出报表」功能。

1. 指挥方先写 `task.md`：验收标准写成「在目标机器上打开工具，点导出，10 秒内得到可打开的报表文件」，而不是「实现导出模块」。
2. 规划车道产出 `plan-out.md`（方案与风险）；施工车道照方案施工，产出 `build-out.md`（改了什么、测试实际跑了多少、通过多少）；独立复核车道按验收标准在目标环境真跑一遍，产出 `review-out.md`。
3. 复核发现报表能生成但入口藏在二级菜单里、目标用户找不到——按「已建成、但用户够不着」判未交付，退回施工车道改入口，复核再验。
4. 三份产出文件都在任务文件夹里，任何一环断了，换个会话读文件就能续跑，不用从头解释。

## 设计原则

- **文件传话，不靠人肉转述**：模型之间靠任务文件、报告文件、指令文件交接，每份文件带时间和状态行，可核对、可续跑。
- **验收看核心结果**：功能清单不等于交付；按用户真正要走通的那条主路径验收，未在目标环境验证的就老实标注。
- **额度是预算**：派活前查各通道剩余额度和重置时间；日志里出现额度/鉴权/拒绝等终止信号，就算进程还活着也按停工处理。
- **安全闸门不绕行**：密钥不进任务文件；推送前扫描；需要本人登录/确认的动作，定时任务只暂停提醒，不反复重试。

## 本仓库包含什么、不包含什么

包含：上述 5 个技能的**框架与清单级**方法、任务文件夹模板、安装与使用说明。装上就能用，方法本身完整自洽。

不包含：各家工具的通道级派单配方（具体命令、调度与代理配置）、自动化脚本、提示词库。这些是作者自用打法的一部分，不在本仓库范围内；框架与具体工具解耦，你可以按自己的工具组合落地。

## FAQ

**必须全装吗？** 不用。每个技能独立，只装主打的 multi-model-orchestra 也成立，其余四个按痛点挑。

**支持哪些工具？** 支持 `SKILL.md` 技能格式的工具都可以，例如 Claude Code、Codex、Gemini CLI。技能正文目前以英文为主，README 中文打头。

**有脚本或代码吗？** 没有。本仓库是纯方法与模板（Markdown），无代码依赖；自动化脚本不在本仓库范围内，见上。

**和「一个模型从头干到尾」比，图什么？** 图三件事：复核独立（施工不自验）、交接可核对（文件带状态）、验收诚实（分清建成与验证）。单模型小任务用不上这套，任务一大、多会话一多，差别就出来了。

**方法保证适合我吗？** 不保证。它是作者日常多模型协作流程的整理版，来自真实使用中的反复修正，但团队规模和工具组合不同，细节请按自己的情况调整。欢迎提 issue 说说你的用法和卡点，参与方式见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## Roadmap

- [ ] 中文版技能正文（按反馈优先级推进）
- [ ] 更多任务文件夹模板变体（如纯调研、多仓库并行）
- [ ] 常见卡点的 FAQ 扩充（来自 issue）

以下不在本仓库计划内：通道级派单配方、自动化脚本、提示词库。仓库只维护框架、模板与清单。

许可证：[MIT](LICENSE)。

---

## English

**agent-orchestra-skills** is a small set of Agent Skills for people who run several AI coding models/sessions at once (Claude Code, Codex, Gemini CLI, etc.) and need them to work as one team instead of stepping on each other.

One coordinator splits the work, dispatches it, relays outputs through files, and accepts by core outcome. The human sets scope and budget and makes decisions — never relays prompts by hand. Three rules: the reviewer is never the builder; handoffs are files with timestamps and status lines, not chat relay; only "verified on the target surface" counts as delivered.

- **multi-model-orchestra** (flagship): plan / build / independent-review split, file-bridge handoff protocol, parallel lanes, quota-and-log watching principles, acceptance by core outcome.
- **git-push-secret-scan**: a pre-push secret-scan gate that reports only shapes and counts, stops the push on any hit, and covers automated sync routes too.
- **auth-gated-scheduled-watches**: scheduled watches that need a login — separate trigger checks from the gated action, pause for the human instead of retrying, and stop on rate limits.
- **layered-large-document**: build large documents in approved layers — summary, outline, contents, heading skeleton, then section by section.
- **rendered-artifact-visual-check**: inspect the rendered deliverable itself before delivery; empty promised content, black-block images, and broken layout are hard failures.

Install in three steps: copy any folder under `skills/` into your tool's skills directory (e.g. `~/.claude/skills/`), copy the [examples/task-folder](examples/task-folder/) template and write the acceptance test before dispatching, then start a new session.

Scope, honestly: this repo contains the framework, checklists, and templates — complete and usable as-is. It does not contain channel-specific dispatch recipes, automation scripts, or a prompt library; those stay with the author's own setup, and the framework is deliberately tool-agnostic so you can land it on your own stack. MIT licensed.
