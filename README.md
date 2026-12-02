# My Skill List

沉淀我自建与收集的优秀 Agent Skills，覆盖项目协作、研究分析、日常工作与个人兴趣。

希望把实践中有效的方法整理成可复用的工作流：遇到相似问题时，可以直接调用，并在使用中持续改进。

目前收录 **14 项（9 个原创、4 个第三方、1 个改编）**，包括 12 个独立 Skill 和 2 套 Skill 集合，主要面向 **Codex** 使用。

## Skills 导航

| 场景 | Skills | 收录日期 |
| --- | --- | --- |
| 🤝 Agent 协作 | [初始化项目团队](skills/bootstrap-project-agent-team/) | 2026-08-17 |
| 🤝 Agent 协作 | [编排项目团队](skills/orchestrate-project-team/) | 2026-08-17 |
| 🤝 Agent 协作 | [OpenCode 任务委派](skills/opencode/) | 2026-09-07 |
| 🤝 Agent 协作 | [Kimi 设计与开发委派](skills/kimi/) | 2026-09-19 |
| 🤝 Agent 协作 | [项目下一步三件事](skills/project-next-three/) | 2026-09-19 |
| 🧰 Skill 管理 | [发布 Skill](skills/publish-skill/) | 2026-09-06 |
| 🔍 项目研究 | [GitHub 项目速读](skills/github-project-brief/) | 2026-08-17 |
| 🔧 工程实践 | [Matt Pocock Skills](skills/matt-pocock-skills/) | 2026-12-02 |
| 🔧 工程实践 | [Superpowers](skills/superpowers/) | 2026-12-02 |
| 🎨 前端设计 | [Impeccable](skills/impeccable/) | 2026-12-02 |
| 📊 图解与可视化 | [Archify](skills/archify/) | 2026-09-06 |
| 📝 工作记录 | [写日报](skills/write-daily-report/) | 2026-08-17 |
| 💼 求职面试 | [面经整理](skills/interview-experience-organizer/) | 2026-08-17 |
| 🎲 游戏辅助 | [璀璨宝石助手](skills/splendor-web-player/) | 2026-08-17 |

收录日期以各 Skill 或套件首次加入本仓库的 Git 提交日期为准。

## 🤝 Agent 协作

### [初始化项目团队](skills/bootstrap-project-agent-team/) · `bootstrap-project-agent-team`

**原创** · 收录于 2026-08-17 · 为新建或现有项目搭建多 Agent 协作基础。

根据项目需要配置角色、协作协议与任务路由，完成团队初始化和启动握手，为后续开发与验收建立清晰的分工。

**适合用在：** 项目刚启动，或准备将已有项目接入多 Agent 协作流程时。

> 使用 $bootstrap-project-agent-team，为当前项目初始化 Agent 协作团队。

### [编排项目团队](skills/orchestrate-project-team/) · `orchestrate-project-team`

**原创** · 收录于 2026-08-17 · 推进已初始化团队的日常协作与交付。

组织管理、调研、开发和独立验收之间的任务流转，支持团队调整、版本启动、状态查询与失败返修。

**适合用在：** 团队已经搭建完成，需要推进一个版本或了解当前交付进展时。

> 使用 $orchestrate-project-team，查询当前团队状态和版本进展。

这两个 Skill 配套使用：前者负责初始化，后者负责后续运行。完整流程依赖 Codex 的项目、任务与跨任务通信能力。

### [OpenCode 任务委派](skills/opencode/) · `opencode`

**原创** · 收录于 2026-09-07 · 通过本地 OpenCode CLI 委派代码探索、实现与审查任务。

支持附加文件、延续或分叉会话，记录会话 ID、任务结果与执行摘要。默认使用 OpenCode 本地配置的模型，仅在明确指定时传入模型参数。

**适合用在：** 希望让 OpenCode 分析项目、完成开发或提供独立代码审查时。

> 使用 $opencode，检查当前项目的代码结构，说明主要模块及其职责。

需要 Bash、jq、已安装的 OpenCode CLI 和可用的模型认证；支持执行本地命令的 Agent 均可使用。执行权限由 OpenCode 本地配置决定，附加文件会发送给选定的模型服务。

### [Kimi 设计与开发委派](skills/kimi/) · `kimi`

**改编** · 收录于 2026-09-19 · 通过本地 Kimi Code CLI 委派 UI/UX 设计、前端实现、代码评审与媒体分析。

支持优先文件提示、会话续接、紧凑进度与 Markdown 结果，适合需要界面设计判断的开发任务；仅在明确要求 Kimi 或选择本 Skill 时调用。

**适合用在：** 希望让 Kimi 评审界面、优化前端实现或分析本地截图与视频时。

> 使用 $kimi，评审当前项目的页面布局，并给出改进建议。

上游支持 macOS/Linux，依赖 Bash 3.2+、jq 和已安装并认证的 Kimi Code CLI；本仓库增加 Windows Git Bash 适配及 Kimi CLI 1.50.0 的非交互输出兼容。非交互模式可能修改文件或执行命令，图片生成与编辑不属于本 Skill 的能力。

来源：[oil-oil/kimi](https://github.com/oil-oil/kimi)，基于上游提交 [d0ef340](https://github.com/oil-oil/kimi/tree/d0ef34045f78333c6652e7c977da19c6ee83b2a4)。保留 MIT 许可证及品牌声明，并改编 Skill 和脚本以支持 Windows 路径、UTF-8、JSONL 输出与会话恢复提示。

### [项目下一步三件事](skills/project-next-three/) · `project-next-three`

**原创** · 收录于 2026-09-19 · 综合项目会话与实际进展，选出近期最值得做的三件事。

通过 Kimi 多轮讨论核验候选与取舍，分别给出事项、原因、收益、工作计划和工作量。优先选择小范围、可验收的行动，排除已完成事项，并根据用户反馈校准后续判断。

**适合用在：** 项目信息分散在多个会话中，需要决定下一步做什么，或重新评估此前建议时。

> 使用 $project-next-three，分析当前项目下一步最值得做的三件事。

依赖已安装并认证的 [Kimi Skill](skills/kimi/)，以及可访问的项目会话或导出记录；会披露历史覆盖缺口，默认只给建议，规则持久修改遵循用户授权。

## 🧰 Skill 管理

### [发布 Skill](skills/publish-skill/) · `publish-skill`

**原创** · 收录于 2026-09-06 · 将指定的本地 Skill 发布或更新到本仓库。

按名称或路径定位源 Skill，整理运行所需文件，在独立工作区中同步 README 的导航、详细介绍、目录树与来源信息，再完成检查、提交、推送发布分支与创建 PR。完成检查后等待用户亲自在 GitHub 合并；核验 PR 已合并后，同步本地目标分支并清理本次临时分支和 worktree。也支持只创建 PR 或仅预览发布差异。

PR 创建遇到工具限制时，先核验是否已创建，再按条件尝试一个已授权的替代通道；无法确认结果则保留现场，避免重复创建。

**适合用在：** 新建了一个 Skill，或更新了已有 Skill，希望快速同步到自己的收藏仓库时。

> 使用 $publish-skill，把 github-project-brief 推到我的仓库。

默认目标固定为 `Richard-zeng/my-skill-list`，需要 Git、可用的 GitHub PR 工具以及推送和创建 PR 的权限；合并由用户亲自执行，并遵循仓库的 CI 与审批要求；其他使用者需先将目标仓库配置改为自己的地址。

## 🔍 项目研究

### [GitHub 项目速读](skills/github-project-brief/) · `github-project-brief`

**原创** · 收录于 2026-08-17 · 将公开 GitHub 仓库整理为有证据的中文项目分析报告。

结合 README、代码结构、Issue、Release 与提交记录，梳理项目定位、实现方式、活跃情况和使用限制，帮助判断是否值得学习、集成或二次开发。

**适合用在：** 发现一个感兴趣的开源项目，想先理解它解决什么问题、适不适合自己时。

> 使用 $github-project-brief，分析 https://github.com/owner/repo，重点判断它是否适合接入我的工作流。

## 🔧 工程实践

### [Matt Pocock Skills](skills/matt-pocock-skills/)

**第三方套件** · 收录于 2026-12-02 · 用于需求澄清、代码库设计、调试、测试驱动开发与代码评审。

按上游发布清单收录 27 个 Skill，分为[工程实践](skills/matt-pocock-skills/skills/engineering/)和[生产力](skills/matt-pocock-skills/skills/productivity/)两个目录。使用工程类 Skill 前，可在目标项目中运行 `$setup-matt-pocock-skills`，配置 Issue 跟踪、分流标签和文档位置。

Codex CLI 也可通过上游市场安装整套插件：

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

来源：[mattpocock/skills v1.3.2](https://github.com/mattpocock/skills/releases/tag/v1.3.2)，对应提交 [d1478fc](https://github.com/mattpocock/skills/commit/d1478fcb140db0b93c0c8df17bcfd311844749d0)。

### [Superpowers](skills/superpowers/)

**第三方套件** · 收录于 2026-12-02 · 将需求澄清、实现规划、测试驱动开发、系统化调试和交付验收串成开发流程。

本仓库收录上游的 [15 个 Skill](skills/superpowers/skills/)及配套脚本。手动安装时，把相互依赖的 Skill 目录复制到同一安装位置。需要完整的 Codex 插件体验时，从 Codex 插件市场搜索并安装 `Superpowers`。[官方安装说明](https://github.com/obra/superpowers/tree/v7.0.2#codex-app)

来源：[obra/superpowers v7.0.2](https://github.com/obra/superpowers/releases/tag/v7.0.2)，对应提交 [22f0b46](https://github.com/obra/superpowers/commit/22f0b463e7a5e579904dd6211a520321035526f7)。

## 🎨 前端设计

### [Impeccable](skills/impeccable/) · `impeccable`

**第三方** · 收录于 2026-12-02 · 用于前端界面设计、布局与排版优化、设计评审和可访问性审查。

收录上游 Codex 版 Skill，包括参考资料、脚本和引擎校验清单。复制目录后，可在 Codex 运行 `$impeccable init`。本地缺少引擎时，启动脚本会下载并校验对应平台的二进制文件。若需要安装设计钩子，可在目标项目运行 `npx impeccable install`，再到 Codex 的 `/hooks` 批准。[官方安装说明](https://github.com/pbakaus/impeccable/tree/skill-v4.13.0#installation)

来源：[pbakaus/impeccable Skill 4.13.0](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.0)，对应提交 [ffa209d](https://github.com/pbakaus/impeccable/commit/ffa209d130a8f7dd46f63b461d26c7d3f0a32911)。

## 📊 图解与可视化

### [Archify](skills/archify/) · `archify`

**第三方** · 收录于 2026-09-06 · 将自然语言、Mermaid 或代码结构转为可交互的图解。

支持架构图、工作流、时序图、数据流与生命周期图，输出可独立打开的 HTML，帮助理解系统结构和运行过程。

**适合用在：** 梳理项目架构、解释复杂流程，或将代码中的关系整理成可浏览的图解时。

> 使用 $archify，为这个项目生成可交互的架构图。

需要 Node.js 18 或更高版本；真实浏览器校验还需要 Chrome/Chromium。当前收录版本为 `2.17.0-dev.1`，固定至上游提交 [d8e4daf](https://github.com/tt-a1i/archify/tree/d8e4daf2610d512821365f41b139d874b29efe81/archify)。

来源：[tt-a1i/archify](https://github.com/tt-a1i/archify)。本仓库采用上游工具整理独立运行包，保留 Skill 正文与运行代码，移除开发依赖和开发命令。可设置 `ARCHIFY_UPDATE_CHECK_DISABLED=1` 关闭可选的联网更新提醒及提醒状态写入。

## 📝 工作记录

### [写日报](skills/write-daily-report/) · `write-daily-report`

**原创** · 收录于 2026-08-17 · 从当天材料中提取工作事实，整理成清晰的日报。

支持基于日记、工作进展、会议记录、飞书材料或已有草稿生成日报，重点区分当天成果、未推进事项、问题与下一步动作。

**适合用在：** 工作信息分散在多处，需要整理成准确、简洁的当日记录时。

> 使用 $write-daily-report，根据以下工作记录整理今天的日报。

使用外部材料需要相应访问能力；迁移到其他项目时，可能需要调整保存路径。

## 💼 求职面试

### [面经整理](skills/interview-experience-organizer/) · `interview-experience-organizer`

**原创** · 收录于 2026-08-17 · 将原始面试记录整理成可复习、可改进的面经。

从逐字稿、面试笔记或面后回忆中整理问答，补充回答改进点、参考回答和可能的后续追问。

**适合用在：** 面试结束后复盘表现，或准备下一轮面试时。

> 使用 $interview-experience-organizer，整理以下面试记录，重点分析回答中的不足和可能的追问。

首次使用会确认背景信息与材料授权范围；个人资料的持久保存需要单独授权。

## 🎲 游戏辅助

### [璀璨宝石助手](skills/splendor-web-player/) · `splendor-web-player`

**原创** · 收录于 2026-08-17 · 分析网页端《璀璨宝石》棋局，提供行动建议或辅助操作。

结合可见牌面、筹码、发展卡与回合状态，检查动作合法性并分析可选策略。

**适合用在：** 想理解当前局面的选择，或在网页对局中获得辅助时。

> 使用 $splendor-web-player，分析当前棋局，说明可选动作和推荐理由。

依赖可用的浏览器控制工具，使用时需确认网页规则与游戏变体。

## 安装与使用

选择需要的 Skill，将包含 `SKILL.md` 的**整个目录**复制到安装位置，保留附带的脚本、模板和参考文件。手动安装套件时，复制套件内各个所需的 Skill 目录。

| 使用范围 | 安装位置 |
| --- | --- |
| 个人全局使用 | `~/.codex/skills/` |
| 当前项目使用 | 项目中的 `.agents/skills/` |

安装后，可通过名称调用：

```text
使用 $github-project-brief 分析 owner/repo
```

也可以通过自然语言表达需求，由 Agent 根据 Skill 描述识别：

```text
帮我研究一下这个 GitHub 项目，看看是否值得集成。
```

每个 Skill 的具体流程、依赖与限制，以对应目录中的 `SKILL.md` 为准。

## 仓库结构

```text
skills/
├── bootstrap-project-agent-team/   # 初始化项目团队
├── orchestrate-project-team/       # 编排项目团队
├── opencode/                       # 通过 OpenCode 委派任务
├── kimi/                           # 通过 Kimi 委派设计与开发任务
├── project-next-three/             # 项目下一步三件事
├── publish-skill/                  # 发布 Skill 到本仓库
├── github-project-brief/           # GitHub 项目速读
├── matt-pocock-skills/              # 工程实践与生产力套件
├── superpowers/                     # 软件开发工作流套件
├── impeccable/                     # 前端设计与评审
├── archify/                        # 可交互图解
├── write-daily-report/             # 写日报
├── interview-experience-organizer/ # 面经整理
└── splendor-web-player/            # 璀璨宝石助手
```

独立 Skill 以目录内的 `SKILL.md` 为入口，按需附带参考资料、脚本和其他资源。套件保留上游的子目录结构，各 Skill 有自己的 `SKILL.md`。

## 来源与致谢

Matt Pocock Skills 和 Superpowers 分别保留上游的 [MIT LICENSE（Matt Pocock）](skills/matt-pocock-skills/LICENSE)和 [MIT LICENSE（Jesse Vincent）](skills/superpowers/LICENSE)。

Impeccable 由 Paul Bakaus 创建，遵循包内 [Apache-2.0 LICENSE](skills/impeccable/LICENSE)，第三方素材与衍生内容见[上游保留的声明](skills/impeccable/NOTICE.md)。

Archify 代码遵循包内 [MIT LICENSE](skills/archify/LICENSE)，保留 tt-a1i 与 Cocoon AI 的版权信息；品牌图标另见 [第三方素材声明](skills/archify/THIRD_PARTY_NOTICES.md)。

Kimi 遵循包内 [MIT LICENSE](skills/kimi/LICENSE)，保留 Kimi Skill contributors 的版权信息；Kimi 品牌标识不属于该 MIT 许可，另见 [品牌声明](skills/kimi/NOTICE)。

本仓库暂未设置统一许可证，各 Skill 的版权与许可按其对应说明处理。后续收录的第三方作品会注明原作者、项目链接及许可信息；基于他人作品修改的版本会标注为“改编”。
