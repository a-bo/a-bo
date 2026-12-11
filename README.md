<h1 align="center">Hi, I'm a-bo</h1>

<p align="center">
  AI 应用与具身智能实践者，关注可落地的 AI 项目、开发者工具和机器人智能系统。
</p>

<p align="center">
  <a href="https://github.com/a-bo/ai-project-ideas">AI Project Ideas</a> ·
  <a href="https://github.com/a-bo/awesome-embodied-ai-cn">Embodied AI CN</a> ·
  <a href="https://github.com/a-bo?tab=repositories">Projects</a> ·
  <a href="mailto:1499552846@qq.com">Email</a>
</p>

---

## 我在做什么

我现在主要维护两条开源主线：

### AI Project Ideas

[AI Project Ideas](https://github.com/a-bo/ai-project-ideas)：

> 当前索引收录 35 个 AI 项目方向，部分已补充详细 MVP 方案；持续完善实现指南。

最新把 `AI GitHub Profile Maker` 推进到可运行的事实层、生成输出校验与确定性 Markdown 导出边界：公开资料与仓库分页、README 预筛选、冲突检测，以及 A01–A10 与渲染边界的 17 个自动化测试已落地；模型供应商、页面和部署仍未实现。

这个项目不是简单收集“点子”，而是把每个 AI 项目拆成可以直接开干的方案，包括：

- 目标用户
- 真实痛点
- MVP 功能范围
- 推荐技术栈
- 页面 / 模块结构
- 实现步骤
- 可扩展方向
- 简历包装方式
- 开源传播标题

### Awesome Embodied AI CN

[Awesome Embodied AI CN](https://github.com/a-bo/awesome-embodied-ai-cn)：

> 中文具身智能资源库：论文、课程、开源项目、数据集、仿真环境、机器人平台和学习路线。

这个项目关注：

- Vision-Language-Action
- Robot Learning
- Imitation Learning
- Simulation / Sim2Real
- ROS / ROS2
- Robot Agent

## 适合谁

[AI Project Ideas](https://github.com/a-bo/ai-project-ideas) 面向这些人：

- 想做 AI 开源项目的开发者
- 想准备简历项目 / 毕设 / 作品集的学生
- 想用 AI 做副业或产品验证的独立开发者
- 想学习 AI Agent、RAG、MCP、LLM App 的工程实践者
- 想找 GitHub 项目方向但不想再做烂大街 Demo 的人

## 我关注的方向

- AI 应用开发
- AI 项目创意和 MVP 设计
- 开发者工具
- AI Agent / MCP / RAG
- 具身智能 / 机器人学习 / VLA
- GitHub 开源项目增长
- Go / Kubernetes / DevOps 工程实践

## 推荐项目

### AI Project Ideas

[github.com/a-bo/ai-project-ideas](https://github.com/a-bo/ai-project-ideas)

一个帮助开发者找到 AI 项目方向的开源仓库。每个 idea 不只是一句话，而是包含目标用户、痛点、MVP、技术栈、实现步骤和传播标题。

当前已包含：

- Developer Tools
- Job & Career
- Productivity
- Content Creation
- AI Agent
- Business

### Awesome Embodied AI CN

[github.com/a-bo/awesome-embodied-ai-cn](https://github.com/a-bo/awesome-embodied-ai-cn)

一个面向中文开发者的具身智能资源库，整理论文、开源项目、数据集、课程、仿真环境和学习路线。

当前已包含：

- Papers
- Projects
- Datasets
- Courses
- Roadmap

## 最近内容\n\n- 2026-12-11：[Habitat PointNav reset 证据记录校验器](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/habitat-pointnav-reset-record-validator.md) 新增 zero-action reset JSON 的离线结构检查；已对完全合成的 blocked/R0 fixture 与 10 个 Node.js 测试执行验证，未运行 Habitat 仿真。附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-12-11-habitat-reset-record-validator.md)。\n\n- 2026-12-09：[Habitat PointNav 首个 episode 复查路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/habitat-pointnav-reset-metric-review.md) 新增 R0–R5：固定版本/配置、场景与 episode、传感器、一次 reset 的观测摘要和 measurement 口径；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-12-09-habitat-pointnav-reset.md)。本次仅核验 Habitat 一手资料，未安装 Habitat-Sim/Habitat-Lab、下载数据、执行 `reset()`/`step()`、训练或评测。\n\n- 2026-12-07：[AI Feedback-to-Experiment Planner](https://github.com/a-bo/ai-project-ideas/blob/main/ideas/ai-feedback-to-experiment-planner.md) 新增完整 MVP 方案：将操作者导入的脱敏反馈拆为可回查观察、候选主题、反证/覆盖缺口、可证伪假设与默认未审批的实验草案；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-12-07-feedback-to-experiment-planner.md)。本次仅完成设计，未导入真实反馈、调用模型、读取 CRM/客服/埋点、联系用户、创建实验、修改 feature flag 或得到产品指标结论。\n\n- 2026-12-04：[robosuite reset 证据记录校验器](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/robosuite-lift-reset-record-validator.md) 新增 Lift/Panda 零 action reset 记录的离线结构检查；已对完全合成的 blocked/R0 fixture 与 10 个 Node.js 测试执行验证，未运行 robosuite/MuJoCo 或仿真。附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-12-04-robosuite-reset-record-validator.md)。\n\n- 2026-12-02：[robosuite 首个 Lift reset 复查路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/robosuite-lift-reset-review.md) 新增 R0–R4：固定 robosuite/MuJoCo/Python 来源、Lift/Panda 与渲染/观测契约，只保存一次 `reset()` 的实际观测和 `env.step()` 为 0 的零动作证据；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-12-02-robosuite-lift-reset.md)。本次仅核验官方资料，未安装 robosuite/MuJoCo、运行 reset、渲染、随机 action、训练或控制硬件。

- 2026-11-30：[Database Migration Evidence Reviewer 离线校验器](https://github.com/a-bo/ai-project-ideas/blob/main/docs/database-migration-evidence-reviewer-validator.md) 已为合成单环境迁移 review 记录提供 evidence、快照、演练与回退准备的结构校验，10 个验收测试通过；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-11-30-database-migration-evidence-validator.md)。只运行合成 fixture，未连接数据库、读取真实 schema、执行 SQL、备份、迁移或回退。

- 2026-11-27：[MuJoCo 接触与初始状态复查路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/mujoco-contact-initial-state-review.md) 新增 C0–C5 人工复查顺序：固定模型身份、初态来源、候选 geom 过滤与导入 contact 日志，避免由截图或静态 XML 推出运行时接触；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-11-27-mujoco-contact-review.md)。本次仅核验官方资料，未安装/运行 MuJoCo、加载模型、执行 `mj_step`、训练策略或控制硬件。

- 2026-11-25：[AI Database Migration Evidence Reviewer](https://github.com/a-bo/ai-project-ideas/blob/main/ideas/ai-database-migration-evidence-reviewer.md) 新增完整 MVP 方案：把操作者导入的迁移意图、schema 摘要、影响清单、演练与回退准备分为可回查事实、阻断项、待确认问题与人工动作；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-11-25-database-migration-evidence-reviewer.md)。本次仅完成设计，未连接数据库、读取真实 schema、生成/执行 SQL、备份、迁移、回退或访问生产数据。


- 2026-11-23：[Feature Flag Rollout Reviewer 离线校验器](https://github.com/a-bo/ai-project-ideas/blob/main/docs/feature-flag-rollout-reviewer-validator.md) 已提供单环境、证据 ID、阶段顺序、停止条件、回滚角色与观测归属的合成记录校验，10 个验收测试通过；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-11-23-feature-flag-rollout-validator.md)。只运行合成 fixture，未连接或修改远程 flag、监控或生产环境，也未执行放量、回滚或审批。

- 2026-11-20：[ManiSkill 首个 episode 复查路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/maniskill-first-episode-record.md) 新增 E0–E4 记录门禁，要求先固定任务卡、版本/资产、观测与控制模式、reset seed、两个结束信号和证据，再比较策略；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-11-20-maniskill-first-episode.md)。本次仅核验官方资料，未安装 ManiSkill、运行仿真、训练策略、生成视频或控制硬件。

- 2026-11-18：[AI Feature Flag Rollout Reviewer](https://github.com/a-bo/ai-project-ideas/blob/main/ideas/ai-feature-flag-rollout-reviewer.md) 新增完整 MVP 方案，将操作者导出的开关快照、灰度阶段和摘要观测分为可回查事实、阻断项、待确认问题与人工动作；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-11-18-feature-flag-rollout-reviewer.md)。本次仅完成设计，未读取或修改远程开关、监控或生产控制面，未运行灰度/回滚或宣告发布成功。

- 2026-11-13：[LeRobot HIL 纠错记录校验器](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/lerobot-hil-correction-record-validator.md) 已提供零依赖 Node.js 离线校验、完全合成的 `aborted / corrections_only` 样例与 10 个验收测试，拒绝缺字段、断裂时间线、无暂停 trigger、不完整人工纠错记录与常见 token 形态；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-11-13-lerobot-hil-record-validator.md)。仅执行合成 fixture 校验，未安装 LeRobot、连接硬件、执行 rollout、暂停/接管、采集数据、训练或评估。

- 2026-11-11：[CI Failure Evidence Navigator 离线校验器](https://github.com/a-bo/ai-project-ideas/blob/main/docs/ci-failure-evidence-validator.md) 已提供合成事件、零依赖 Node.js 校验与 10 个验收测试，拒绝跨运行混入、截断证据的根因断言、疑似 token、无效 SHA 和自动远程动作；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-11-11-ci-failure-evidence-validator.md)。仅执行合成 fixture 校验，未导入真实 CI 日志、运行或重跑 CI，亦未定位或修复真实故障。

- 2026-11-09：[AI API Contract Drift Reviewer](https://github.com/a-bo/ai-project-ideas/blob/main/ideas/ai-api-contract-drift-reviewer.md) 新增完整 MVP 方案，把操作者导入的 API 契约变化、待确认影响和覆盖未知项分开，并让每条观察回链到来源指针与证据 ID；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-11-09-api-contract-drift-reviewer.md)。本次为设计文档，未导入真实契约、扫描仓库、运行 API、生成代码或验证兼容性。
- 2026-11-06：[LeRobot 人机接管纠错记录路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/lerobot-hil-correction-record.md) 区分 corrections-only 与连续记录，并用 S0–S6、segment 化记录、停止条件和训练前审查约束 policy → human 的交接；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-11-06-lerobot-hil-correction-record.md)。本次仅核验官方资料，未安装 LeRobot、连接硬件、执行 rollout、采集数据或训练。
- 2026-11-04：[AI CI Failure Evidence Navigator](https://github.com/a-bo/ai-project-ideas/blob/main/ideas/ai-ci-failure-evidence-navigator.md) 新增 CI 故障证据、未知项和人工检查单的完整 MVP 方案；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-11-04-ci-failure-evidence-navigator.md)。本次为设计文档，未连接 GitHub、导入真实日志、运行或重跑 CI、修改代码或验证修复。
- 2026-11-02：[LeRobot 真机策略零动作验收路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/lerobot-policy-zero-action-gate.md) 把首次策略部署拆为 R0–R5：现场、身份映射、标定、静态 observation、策略匹配与受控首动；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-11-02-lerobot-zero-action-gate.md)。本次只核验官方资料，未安装 LeRobot、连接硬件、执行 rollout、运行仿真或控制机器人。
- 2026-10-30：[Dependency Upgrade Navigator 升级证据记录校验器](https://github.com/a-bo/ai-project-ideas/blob/main/docs/dependency-upgrade-navigator-record-validator.md) 已提供零依赖 Node.js 记录结构校验、合成 fixture 和 10 个离线验收测试；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-10-30-dependency-evidence-validator.md)。它未扫描、安装、更新或测试任何真实依赖，测试通过仅表示记录结构符合契约。
- 2026-10-26：[AI Dependency Upgrade Navigator](https://github.com/a-bo/ai-project-ideas/blob/main/ideas/ai-dependency-upgrade-navigator.md) 新增依赖升级的只读证据、未知项、验证与回滚方案；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-10-26-dependency-upgrade-navigator.md)。这是设计与实现路线，未执行升级、测试或 CI。
- 2026-10-23：[Isaac Lab 运行记录校验器](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/isaac-lab-run-record-validator.md) 已提供 E0–E5 结构、零依赖 Node.js 离线校验器与合成阻塞样例；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-10-23-isaac-lab-run-record.md)。本次只验证记录格式，未运行 Isaac Lab、容器、仿真或训练。
- 2026-10-21：[Isaac Lab 无界面训练前检查路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/isaac-lab-headless-preflight.md) 把 release / 镜像、GPU、容器挂载权限、headless 与视频模式、日志和 checkpoint 拆成 E0–E5 证据门禁；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-10-21-isaac-lab-headless-preflight.md)。本次仅核验官方资料，未安装或训练 Isaac Lab。
- 2026-10-19：[Profile Markdown 渲染与发布前检查](https://github.com/a-bo/ai-project-ideas/blob/main/examples/github-profile-fact-layer/src/profile-renderer.mjs) 已覆盖数量冲突描述省略、Pinned 未核验声明和未知证据拒绝；17 个测试通过。附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-09-28-profile-maker-markdown-review.md)，未接入真实模型或自动写入 GitHub。
- 2026-10-16：[ROS 2 感知—执行门禁 JSONL 证据模板](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/ros2-camera-frame-evidence-template.md) 为候选点、带源时间的 TF 查询与“不发运动”的四类拒绝路径提供可审计记录格式；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-10-16-camera-gate-evidence.md)。文档使用合成样例与离线检查，未运行 ROS 2、仿真或硬件。
- 2026-10-14：[ROS 2 相机坐标与时间戳检查路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/ros2-camera-frame-contract.md) 明确感知到执行之间的 `frame_id`、源时间戳、`CameraInfo` 与 TF 查询门禁，并列出四类“拒绝而不执行”的失败样本；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-10-14-camera-frame-contract.md)。本次仅核验 ROS 官方文档与消息定义，未运行 ROS 2、仿真或真机。
- 2026-10-08：[LeRobot 训练前数据审计路线](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/lerobot-dataset-audit.md) 已补充浏览器/本地两轮审计、格式版本边界、许可证与训练门禁；附[中文短帖](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/content/2026-10-08-lerobot-dataset-audit.md)。已核验官方文档，未安装 LeRobot、下载数据或运行训练。
- 2026-09-23：[Profile Maker 输出 Schema 边界](https://github.com/a-bo/ai-project-ideas/blob/main/examples/github-profile-fact-layer/src/output-validator.mjs) 已覆盖缺字段重试、未知证据拒绝与第二次失败后的确定性降级；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-09-23-profile-maker-schema-boundary.md)。未接入模型 API 或生成 README。
- 2026-09-21：[GitHub Profile Fact Layer](https://github.com/a-bo/ai-project-ideas/tree/main/examples/github-profile-fact-layer) 已提供零依赖 Node.js 实现，10 个测试通过，并在公开账号只读运行中识别到 `100+ / 35+` 来源冲突；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-09-21-github-profile-maker-fact-layer-code.md)。
- 2026-09-18：[AI GitHub Profile Maker MVP 数据契约与验收样例](https://github.com/a-bo/ai-project-ideas/blob/main/docs/ai-github-profile-maker-mvp-contract.md)，补充公开 API 边界、证据分层、来源冲突与失败用例；附[中文短帖](https://github.com/a-bo/ai-project-ideas/blob/main/content/2026-09-18-github-profile-maker-fact-layer.md)，尚未实现代码。
- 2026-09-16：[ROS2 动作闭环实践指南](https://github.com/a-bo/awesome-embodied-ai-cn/blob/main/roadmap/ros2-turtlesim-action-lab.md)，补充 turtlesim 环境、失败注入和验收记录；已核验官方源码，尚未运行仿真。
- 2026-09-16：按 AI Project Ideas 当前索引校正项目数量，区分项目方向与已完成实现。

## 接下来

- 扩展到 100 个 AI 项目创意
- 为 Top 10 项目补充页面设计、数据结构和 Prompt 模板
- 为 Profile Maker 接入具体模型适配器，并保留 Schema 校验、单次重试、确定性降级和发布前 review
- 扩展具身智能资源库到 100+ 资源
- 增加 RT-1、RT-2、OpenVLA、Octo 等论文中文导读
- 持续把 AI 应用开发经验沉淀成可复用的开源内容

## Featured Repositories

| Project | Direction | Why follow |
| --- | --- | --- |
| [AI Project Ideas](https://github.com/a-bo/ai-project-ideas) | AI 应用 / 项目创意 / MVP 设计 | 持续整理可落地的 AI 项目方向，帮助开发者找到能真正开干的开源选题。 |
| [Awesome Embodied AI CN](https://github.com/a-bo/awesome-embodied-ai-cn) | 具身智能 / 机器人学习 / VLA | 面向中文开发者整理论文、项目、数据集、课程、仿真环境和学习路线。 |

我现在更关注持续维护可复用的开源内容，而不是单纯展示历史提交统计。你可以从这两个项目开始了解我正在做的方向。

---

如果你也在做 AI 应用、开发者工具、AI Agent、MCP、RAG、具身智能或机器人学习，欢迎交流。
