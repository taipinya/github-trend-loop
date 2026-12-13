# GitHub 趋势项目观察

本次为 baseline 运行，没有 3 天增量数据，下一次运行才会有 delta 对比；下文出现的 delta_stars / delta_forks / delta_subscribers 均按输入数据原样引用，仅代表本次快照中的累计变化口径，不能当作短期趋势判断。

## 本次结论

三个项目分别代表三条不同的“系统边界外移”路线：iDroid 把异构操作系统运行时搬进普通 App，Orca 把多智能体终端编排搬进桌面/移动/远程运行时，dsh-Go 把编码 Agent 的宿主从电脑搬到手机。它们的共同点是都在挑战“某个能力必须绑定在特定硬件或平台上”的假设，对课程设计和个人项目很有启发：可以从“跨层抽象”“运行时编排”“端侧 Agent 宿主”三个角度切入做实验。

## 报告重点

- 关注项目如何用架构手段绕开传统上需要 root、刷机、专用硬件或云端服务的限制。
- 关注 README 结构透露出的成熟度信号：是否有 Known Issues、架构文档、多语言 README、发布渠道。
- 关注高 star 与高 open issues 并存的项目的两面性：热度高但工程复杂度也高。

## Top 3 项目

### 1. tiann/iDroid
- URL：https://github.com/tiann/iDroid

#### 项目简介
iDroid 属于“跨操作系统运行时/虚拟化”领域。从 README 看，它的目标是让未修改的 iOS 系统在 Android 手机上以普通 App 的形式运行到主屏幕和应用层，并明确声称“不刷机、不 root、不做 CPU 模拟”。技术上可能涉及 ARM 指令集层面的兼容、系统服务与图形栈的桥接、以及把 iOS 运行时封装进 Android 应用进程或独立沙箱的架构设计。语言为 C++，topics 标注 android、ios、virtual-machine，说明核心工作量在底层运行时与虚拟化层，而不是 UI 层。

#### 为什么值得关注
stars 约 1.1 万、forks 约 1200，delta_stars 为 7047，说明该项目在本次快照口径下获得了大量关注；subscribers 仅 58，delta_subscribers 33，说明“深度跟踪者”比例不高，更像是话题性驱动的传播。open_issues 高达 548，配合 README 中单独列出 KNOWN-ISSUES.md，暗示项目处于早期高复杂度阶段。最近 push 时间为 2026-12-13，说明仍在活跃开发。topic 中的 virtual-machine 与描述中的“No CPU emulation”形成有趣张力，值得从架构角度验证其真实技术路线。

#### README 摘要
中文说明：README 采用典型的“项目 Logo + 一句话定位 + 徽章链接 + 正文”结构，开头用居中的标语强调“在 Android 上原生运行未修改的 iOS，无需刷机、无需 root、无需 CPU 模拟”，随后给出官网、APK 下载、演示视频、Known Issues 和 Discussions 入口，正文继续解释运行范围（到主屏幕和应用）以及依赖手机 ARM 能力。整体更像面向尝鲜用户和好奇开发者的项目门户，而不是完整开发者文档。

摘要线索：`Run unmodified iOS natively on Android, inside an ordinary app. No flashing. No root. No CPU emulation.`；`iDroid runs an unmodified iOS system on Android — up to the Home Screen and apps — natively on your phone's arm…`。从这些线索看，README 重点在“能力声明”和“边界说明”，具体实现细节可能需要看源码和 Known Issues。

#### 具体怎么用
建议从三个层面理解：第一，看 README 的能力边界声明，明确它到底运行到哪一层（主屏幕、应用、系统服务）；第二，结合 C++ 语言和 virtual-machine topic，去源码中找运行时加载、指令翻译或兼容层、图形与输入桥接相关模块；第三，读 KNOWN-ISSUES.md 和 Discussions，理解当前失败模式和社区反馈。探索路径可以是“先建立系统分层图，再对照源码验证每一层如何落地”，而不是直接跑 APK。

#### 适合谁关注
适合对操作系统、虚拟化、指令集兼容、移动系统底层感兴趣的高年级本科生和研究生；也适合想做“跨平台运行时”课程设计或毕业设计的同学，把它当作架构分析样本。

#### 应用场景示例
- 移动端兼容性测试实验室：在 Android 设备上构造异构系统运行环境，用于研究 App 在不同系统运行时下的行为差异。
- 安全研究与沙箱隔离：把异构系统封装进普通 App 进程，探索移动端隔离与权限边界的研究场景。
- 教学演示平台：在操作系统或虚拟化课程中，用真实项目讲解“不做 CPU 模拟”时如何实现跨系统运行。
- 旧应用迁移评估：在受控环境中观察特定 iOS 应用在非原生宿主上的可用性，辅助迁移决策。

#### 风险或局限
许可证为 GPL-3.0，衍生分发需注意开源义务。open_issues 数量大，说明成熟度和稳定性存疑；README 的能力声明需要自行验证，不能当作生产可用结论。项目涉及 iOS 系统与 Apple 生态，法律与合规风险需要读者自行评估。底层 C++ 虚拟化工程复杂度高，个人复现成本可能很大。

### 2. stablyai/orca
- URL：https://github.com/stablyai/orca

#### 项目简介
Orca 属于“多智能体编排 / Agent IDE / 终端运行时”领域。描述说明它可以让用户用自己的订阅运行一队 bot（如 Claude Code、Grok、Codex 等），并覆盖桌面、移动和远程运行时。语言为 TypeScript，topics 包含 agent-ide、ai-agents、orchestration、swarm、terminal、worktrees、runtime 等，说明它可能把终端会话、Git worktree 隔离、多 Agent 调度和跨端控制结合起来，形成一个“Agent 工作台”。从 README 看更像是产品化程度较高的工具，而非纯研究原型。

#### 为什么值得关注
stars 约 17.9 万、forks 约 1.15 万，delta_stars 为 6990，体量在三个项目中最大；subscribers 211、delta_subscribers 为 0，说明本次快照中深度订阅没有增长。open_issues 高达 12655，配合 MIT 许可证和 Discord 社区入口，说明项目采用开放协作但问题积压明显。topics 中出现 yc-backed 标签，属于项目自述信息，读者应把它当作背景而非事实背书。最近 push 时间为 2026-12-13，活跃度高。

#### README 摘要
中文说明：README 以居中 Logo、项目名、徽章（stars、下载量、许可证、Discord）开头，属于典型的产品型 README 结构，强调可下载、可加入社区、许可证清晰。正文预计围绕“用自己的订阅运行 bot 舰队”“桌面/移动/远程运行时”展开，并可能包含功能列表、截图或演示、快速开始入口。整体结构偏向用户获取和社区运营，技术细节可能需要看 docs 目录。

摘要线索：`Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.`；README 中出现 releases 下载量徽章与 Discord 徽章。这些线索说明项目重视分发渠道和社区反馈闭环。

#### 具体怎么用
建议从“编排模型”入手：先看 topics 中的 worktrees、terminal、runtime，理解它如何为每个 bot 分配隔离工作区；再看 agent-ide 与 orchestration 相关模块，理解任务如何被拆分、调度和回收；最后看桌面/移动/远程三种运行时的边界如何抽象。探索路径可以是“画一张从用户指令到 bot 执行再到结果回收的数据流图”，再对照 TypeScript 源码验证。README 中的下载与社区入口可作为了解产品形态的辅助，而不是安装教程。

#### 适合谁关注
适合对 AI Agent 工程化、终端工具、多任务编排感兴趣的学生和个人开发者；也适合想做“Agent 工作台”“多 Agent 协作实验平台”课程设计的同学，把它当作产品架构参考。

#### 应用场景示例
- 研发团队的代码审查流水线：让多个 bot 分别负责静态检查、变更摘要和测试建议，由编排层汇总结果。
- 企业内部的自动化运维值班：用多 bot 分工处理日志排查、告警归因和工单草稿，人工只做最终确认。
- 个人开发者的多项目并行开发：用 worktree 隔离不同分支任务，让不同 bot 在各自工作区独立推进。
- 远程运行时托管：把 bot 舰队部署在远程机器上，通过桌面或移动端统一指挥。

#### 风险或局限
open_issues 超过 1.2 万，说明问题积压和工程复杂度都很高，生产成熟度需要谨慎判断。项目依赖用户自有订阅和第三方模型服务，成本与可用性受外部影响。topics 中的 yc-backed 属于项目自述，不应作为独立事实引用。MIT 许可证较宽松，但多 Agent 编排涉及权限、密钥和终端执行安全，实际部署需要额外隔离设计。

### 3. ccch1mneyyy/dsh-Go
- URL：https://github.com/ccch1mneyyy/dsh-Go

#### 项目简介
dsh-Go 属于“端侧 AI 编码 Agent 宿主 / 移动 Agent 客户端”领域。描述说明它把 DeepSeek Harness 装进口袋：既能在手机本机运行，也能遥控电脑。语言为 Dart，topics 包含 flutter、android-app、ai-agent、coding-agent、deepseek、dsh-tui、dsh-plugin 等，说明它可能是 Flutter 跨端应用，围绕 DeepSeek Harness 构建移动端壳层、插件机制和 TUI 交互。README 提到 Android 版已发布、iOS 版仍在开发和真机测试，需要 Mac 自行签名编译，说明项目处于多端推进阶段。

#### 为什么值得关注
stars 约 5.1 万、forks 约 2150，delta_stars 为 7521，在本次快照中增量关注度最高；subscribers 114、delta_subscribers 18，深度跟踪者规模相对小。open_issues 1541，说明有一定问题积压但低于 Orca。许可证为 AGPL-3.0，对网络服务分发有较强约束。最近 push 时间为 2026-12-13，活跃度高。README 提供中英文双语和架构文档入口，信息组织比前两个项目更偏工程文档。

#### README 摘要
中文说明：README 以中英文切换开头，随后是 hero 图、平台支持说明（Android 8+ 已发布，iOS 开发中需自行签名）、下载徽章，并链接 iOS 工程说明和架构文档。整体结构包含“平台状态 + 架构入口 + 发布渠道”，比单纯产品页更强调工程可读性。正文预计围绕“手机本机运行”和“遥控电脑”两种模式展开，可能涉及插件、TUI 和 Harness 的集成方式。

摘要线索：`DeepSeek Harness 的手机应用：Android 版已发布；iOS 版仍在开发和真机测试，需在 Mac 上自行签名编译`；`dsh-go — DeepSeek Harness 装进口袋：手机本机运行，也能遥控你的电脑。`。这些线索说明项目核心是“宿主迁移”和“双模式控制”。

#### 具体怎么用
建议从 docs/architecture.md 入手，先理解“手机本机运行”和“遥控电脑”两条数据流如何分叉与汇合；再看 Flutter 应用层如何封装 Harness、插件机制（dsh-plugin）如何扩展能力、TUI 交互如何映射到移动端 UI；最后对照 Android 与 iOS 工程目录，理解跨端差异和签名约束。探索路径可以是“先读架构文档画数据流，再在源码中定位对应模块”，而不是直接编译 APK。

#### 适合谁关注
适合对端侧 AI、移动 Agent、Flutter 跨端开发感兴趣的学生和个人开发者；也适合想做“手机作为 Agent 控制台”或“端云协同编码助手”课程设计的同学。

#### 应用场景示例
- 移动端编码助手：开发者在通勤途中用手机向电脑上的编码 Agent 下发任务并查看进度。
- 远程运维指挥：运维人员在手机上通过 Agent 遥控内网机器执行排查脚本，结果回传到移动端。
- 教学实验平台：在移动开发课程中，用该项目讲解 Flutter 跨端壳层与 Agent 宿主的分层设计。
- 个人知识工作流：把手机作为轻量入口，触发电脑端 Harness 完成文档整理或代码修改草稿。

#### 风险或局限
许可证为 AGPL-3.0，若对外提供网络服务需注意开源义务。iOS 版仍在开发且需自行签名，跨端成熟度不一致。项目依赖 DeepSeek Harness 生态，外部依赖变化可能影响可用性。open_issues 1541 说明仍有较多待解问题；遥控电脑模式涉及远程访问与密钥管理，安全边界需要读者自行评估。README 中的平台声明应视为项目自述，生产可用性需自行验证。

## 数据限制说明

- GitHub 官方并不直接提供全站 3 天增长榜。
- 本报告中的新增 Star、新增订阅、新增 Fork 来自本项目保存的本地 snapshot 对比。
- 第一次运行只是 baseline，第二次运行开始才有更有意义的 3 天增量。
- GitHub Trending 来源于 HTML 页面抓取，可能受页面结构变化影响。
- README 信息可能不完整，具体使用效果需要人工进一步试用确认。
