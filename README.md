# Jev Skills Market

**一个面向自动化、软件测试、金融研究和语音助手的 Jev 技能市场。**

以 TypeSafe 的 Skill 形式组织可安装能力，提供助手入口、技能目录和可测试的辅助工具。
首个登记的技能是独立项目 [Jev Computer Use](https://github.com/kangshifu1/jev-computer-use)。
社区项目，与 TypeSafe、OpenAI 无隶属关系。

> v0.1.2 是仓库形式的技能市场与助手开发预览，不是已上线的商店网站或完整聊天客户端。

## 安装后的使用实测与截图

已在隔离目录从 GitHub 安装 **v0.1.1 的五个 Skill**。真实 Jev 路由 **5/5 通过**，覆盖浏览器、
自动化测试、金融研究、语音架构和普通聊天；另有 **6/6 本地使用检查通过**，包括目录、
外部技能查询、预览、诊断、金融计算和语音打断逻辑。

下图是**根据实际测试 JSON 生成的证据报告截图**，不是已上线的市场应用界面。
所有任务、金融数据均为合成数据，不包含账户、密钥或用户文件路径。

![安装后技能使用与真实 Jev 路由的脱敏证据报告](docs/screenshots/usage-evidence.png)

[测试矩阵与未覆盖范围](docs/TESTING.md) · [原始脱敏记录](docs/usage-verification-2026-09-19.json) · [报告渲染脚本](scripts/render-evidence.mjs)

Computer Use 新增[相同适配器下的耗时比较](https://github.com/kangshifu1/jev-computer-use/blob/main/docs/BENCHMARK.md)：
同一合成三步任务各测三轮，Jev 执行与核验中位数 2.21 秒，含浏览器启动与页面加载的总时间
中位数 **4.41 秒**；当前 Codex 会话逐步调用相同适配器分别为 25.82 秒、**27.06 秒**，
均 3/3 通过。总时间不含测试工具准备、关闭浏览器和写报告；Codex 时间包含思考与工具往返。
**Codex 原生 Browser Skill 仍未测**。

## 两个仓库，各自独立

| 仓库 | 负责什么 |
| --- | --- |
| [jev-computer-use](https://github.com/kangshifu1/jev-computer-use) | 浏览器引擎、Chrome／Chromium 适配器、Computer Use Skill、独立版本 |
| **jev-skills-market** | 技能登记与发现、助手调度、测试／金融／语音工作流 |

市场只登记 Computer Use 的地址和发布版本，不包含其运行时代码。Computer Use 可以独立安装，
也可被其他助手调用；这里的技能不会依赖另一个仓库的本地相对路径。

## 安装

```sh
# 安装本仓库中的五个 Skill；可在安装器里选择
npx skills add https://github.com/kangshifu1/jev-skills-market/tree/v0.1.2 -g -a codex

# 单独安装首个外部技能
npx skills add https://github.com/kangshifu1/jev-computer-use/tree/v0.1.1 --skill jev-computer-use -g -a codex
```

如果只需要助手入口，可加 `--skill jev-assistant`。其他工作流技能按需安装。
使用支持插件市场的 Codex CLI 时，也可选择原生插件形式，二者选一种以免重复：

```sh
codex plugin marketplace add kangshifu1/jev-skills-market
codex plugin add jev-assistant@jev-skills-market
```

原生插件包含本仓库的五个 Skill；外部 Computer Use 仍需独立安装。
安装不会自动建立浏览器连接、配置 API 凭据或连接语音服务。

## 技能目录

| 技能 | 作用 | 交付状态 |
| --- | --- | --- |
| **jev-computer-use** | Jev 决策与浏览器操作，独立仓库 | 外部开发预览 |
| **quantskills** | 发现因子、回测、数据质量与风险工具；接入本市场 Jev 路由 | 外部资源目录，非可直接安装 Skill |
| **jev-assistant** | 组合工作流，发现适合的技能 | 指引＋可执行路由 CLI |
| **jev-automation-test** | 回归／冒烟／接口测试，证据与断言 | 工作流 Skill |
| **jev-finance-research** | 可追溯研究、历史与模拟绩效分析 | 工作流＋本地收益／回撤计算 |
| **jev-voice-assistant** | 语音聊天和工具执行的分层设计 | 架构＋可取消会话状态机 |
| **typesafe-ai** | TypeSafe 官方开发指引，保留来源与许可 | 原文导入 |

机器可读目录：[catalog.json](plugins/jev-assistant/skills/jev-assistant/references/catalog.json)。
目录状态不是安装状态，也不是实测能力承诺。

## 每日发现：2026-12-26（main）

新增 Google ADK Python（22826★）、AIStock（367★）与 MinusPod（650★），分别登记实验性分类器、Jev 模拟策略和转录广告检测；均仅源码审核、未实测。目录现有 420 项。[审核记录](docs/discovery/2026-12-26.md)

## 每日发现：2026-12-23（main）

新增 Lens（130★）、LangChain Elixir（1220★）与 Issue Graph（229★），均保留固定提交、使用前提及许可证来源，仅源码审核、未实测；目录现有 417 项。[审核记录](docs/discovery/2026-12-23.md)

## 每日发现：2026-12-21（main）

新增 Localix CLI（384★）与 AI Chatbot Framework（2189★），均为源码审核、未实测。同时合并 3 组仓库迁移重复项，补齐 119 项仓库 ID，保留旧查询 ID 和历史来源；目录现有 414 项。[审核与身份修正记录](docs/discovery/2026-12-21.md)

## 每日发现：2026-12-19（main）

新增 Doppio（130★）macOS 桌面助手，目录共 415 项。核验 Jev 配置、请求与结果处理链；仅审核源码，未实测，系统权限及可选模型条款已注明。[审核与使用条件](docs/discovery/2026-12-19.md)

## 每日发现：2026-12-18（main）

新增 open-annie（104★）语音角色应用，目录共 414 项。核验 Jev 转录判断与角色动作链；仅审核源码，未实测，预览/回放和素材许可证范围已注明。[审核与使用条件](docs/discovery/2026-12-18.md)

## 每日发现：2026-12-17（main）

新增 Vercel AI SDK for Python（214★）和 Mobilerun Agents（490★），目录共 413 项。均为固定源码审核、未实测；实验性接口、手机运行条件及许可证识别差异见审核记录。[审核与使用条件](docs/discovery/2026-12-17.md)

## 每日发现：2026-12-13（main）

新增 ontology-anything（368★）与 AIP（105★），目录共 411 项。分别核验 OpenRouter Jev 抽取判断和 TypeSafe 流程决策链；仅审核源码，未实测。[审核与使用条件](docs/discovery/2026-12-13.md)

## 每日发现：2026-12-10（main）

新增 Laravel AI SDK（1302★）、Pi 编码工具集（104★）与 Jev 分类对比演示（101★），目录共 409 项。均为源码审核、未实测；演示项目的 README 和许可证完整性限制见审核记录。[审核与使用条件](docs/discovery/2026-12-10.md)

## 每日发现：2026-12-09（main）

新增 After Effects MCP（101★），目录共 406 项。可用 Jev 将动效反馈转为关键帧修改计划；仅审核固定源码，未实测。[审核与使用条件](docs/discovery/2026-12-09.md)

## 每日发现：2026-12-08（main）

新增 mini-harness（266★）编码代理运行器，目录共 405 项。其可选 Jev 操作审批经 OpenRouter 接入；仅审核固定源码，未实测。[审核与使用条件](docs/discovery/2026-12-08.md)

## 每日发现：2026-12-07（main）

新增 AstrBot 表情包管理插件（580★），目录共 404 项。可经第三方 System One 服务选择 Jev；仅核验源码与公开模型目录，尚未实测。[审核与使用条件](docs/discovery/2026-12-07.md)

## 每日发现：2026-12-06（main）

新增 Herdr-Jev（105★）任务分级与多宿主路由插件，目录共 403 项。仅核验固定版本源码、尚未实测；宿主配置修改、代理启动和回退条件见使用说明。[审核与使用条件](docs/discovery/2026-12-06.md)

## 每日发现：2026-12-05（main）

补充核验代码线索，新增 7 项，目录共 402 项。全部仅审阅固定版本源码、尚未实测。OpenClaw 配套运行时与发布状态的限制已单独注明。[审核与使用条件](docs/discovery/2026-12-05.md)

| 项目 | Star 快照 | 登记范围 |
| --- | ---: | --- |
| [vercel/eve](https://github.com/vercel/eve) | 6,209 | Eve 通过 AI SDK 决策接口使用 Jev 做类型化判断，并可从允许列表中选择代理模型。 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,646 | OpenClaw 的 TypeSafe 插件源码接入共享决策接口，支持托管 Jev 的类型化判断。 |
| [openchamber/openchamber](https://github.com/openchamber/openchamber) | 13,518 | OpenChamber 的 Jev 模块提供请求分类和权限待确认判断，通过所选 TypeSafe 或网关端点取得答案。 |
| [TanStack/ai](https://github.com/TanStack/ai) | 3,410 | TanStack AI 的 TypeSafe 适配器通过 HTTP 调用 Jev，并返回类型化答案和用量。 |
| [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate) | 9,302 | Firstmate 的可选派发解析脚本使用 Jev 将任务简述匹配到配置的派发规则。 |
| [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) | 3,386 | Pentest Swarm AI 的 Go Jev 客户端提供发现项真阳性概率和测试策略适合度判断。 |
| [BoundaryML/baml](https://github.com/BoundaryML/baml) | 9,618 | BAML 的 baml_builtins2 标准库源码包含 TypeSafe 客户端，将类型化状态与问题编码为 System One 请求。 |

## 每日发现：2026-12-04（main）

新增 OntoSmith（305★）的 Jev 实体判定集成，目录共 395 项。已核验固定版本的 OpenRouter 调用与规则结合路径，尚未实测。[审核与使用条件](docs/discovery/2026-12-04.md)

## 每日发现：2026-12-03（main）

新增 Roboglot（300★）的 Jev 步骤判断器，目录共 394 项。已审阅固定版本源码，尚未实测；影子模式与实际机器人执行的区别见使用说明。[审核与使用条件](docs/discovery/2026-12-03.md)

## 每日发现：2026-12-02（main）

本轮补充核验代码层面的 Jev 集成，新增 61 个独立仓库，目录共 393 项。全部仅完成固定版本源码核验，尚未实测；实验脚本、正式适配器和额外许可条件分别记录。[审核与使用条件](docs/discovery/2026-12-02.md)

| 项目 | Star 快照 | 本次登记范围 |
| --- | ---: | --- |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,644 | OpenWork EE 自动路由组件通过 Jev 评估候选任务与推理需求。 |
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | 230,482 | OpenCode AI 包提供 Jev 的 System One 决策提供商接口。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 267,524 | Hermes 的独立压缩评估分支通过 OpenRouter Jev 判断工具调用和结果是否应保留。 |
| [vercel-labs/json-render](https://github.com/vercel-labs/json-render) | 19,935 | json-render 的实验组合流程使用 Jev 评估候选并生成受目录约束的界面规格。 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,274 | LiteLLM 的 TypeSafe guardrail 用 Jev 判断已完成工具结果的相关性并清理可省略内容。 |
| [ComposioHQ/composio](https://github.com/ComposioHQ/composio) | 31,394 | Composio 的 TypeSafe 提供商把工具选择与参数判断编译成 Jev 问题，返回调用、部分调用或弃答。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,103 | OpenViking 的 Jev 重排客户端用 Choice 或 Noul 对检索候选评分。 |
| [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | 64,469 | Hindsight 的决策客户端支持将内存操作中的类型化判断交给 Jev。 |
| [zilliztech/deep-searcher](https://github.com/zilliztech/deep-searcher) | 8,410 | Deep Searcher 的独立评估脚本用 Jev 判断信息是否足够以结束检索。 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,316 | oh-my-pi 的原生判断客户端支持 TypeSafe Jev 及其他决策提供商。 |
| [Effect-TS/effect](https://github.com/Effect-TS/effect) | 17,801 | Effect 的 TypeSafe 决策模型实现提交类型化问题并映射返回答案。 |
| [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) | 21,487 | Pydantic AI 的 TypeSafe 模型适配器调用官方 SDK 获取类型化决策。 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 27,672 | agent-desktop 仓库含 Jev 桌面操作策略和执行脚本。 |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | 34,649 | Claude Code Templates 仓库含 Jev 模型档位分类的测量脚本。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,248 | AutoGPT Platform 的 TypeSafe blocks 通过 SDK 请求 Choice、Noul 和 Score 判断。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,253 | LangChain 的 Python TypeSafe 集成提供可调用的类型化分类接口。 |
| [vercel/ai](https://github.com/vercel/ai) | 28,322 | Vercel AI SDK 提供 TypeSafe 决策模型和 experimental_decide 示例。 |
| [agentgateway/agentgateway](https://github.com/agentgateway/agentgateway) | 6,577 | agentgateway 示例通过虚拟模型在 Jev 与 OpenAI 之间执行内容审核判断。 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,212 | Jcode 的共享 Jev 客户端支持 TypeSafe 直连和网关决策请求。 |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | 12,019 | LanceDB 的 TypeSafe 重排器以 Jev 对查询和候选文档进行类型化评分。 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,393 | WorldMonitor 仓库含新闻标题威胁分类的 Jev 请求构造及转发模块。 |
| [zilliztech/memsearch](https://github.com/zilliztech/memsearch) | 2,975 | Memsearch 提供可选远程 Jev 重排器，对项目记忆候选评分。 |
| [zilliztech/GPTCache](https://github.com/zilliztech/GPTCache) | 8,235 | GPTCache 的 Jev 评估器判断缓存答案是否适合复用。 |
| [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 64,933 | AI Hedge Fund 的 Jev 客户端把原生类型化答案适配为研究代理的结构化输出。 |
| [elie222/inbox-zero](https://github.com/elie222/inbox-zero) | 13,199 | Inbox Zero 的决策模型配置支持 TypeSafe Jev 处理邮件相关判断。 |
| [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp) | 28,840 | FastMCP 的实验转换器用 Jev 对调用者可见的工具目录排序。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | 9,343 | Rig 的 rig-typesafeai 模块为 TypeSafe 类型化评估构造请求并使用共享 HTTP 驱动。 |
| [kody-hq/kody](https://github.com/kody-hq/kody) | 1,018 | Kody 的 MCP 搜索在特定条件下通过网关调用 Jev 重排候选。 |
| [ax-llm/ax](https://github.com/ax-llm/ax) | 3,000 | Ax 提供 TypeSafe 类型化请求客户端与模型查询接口。 |
| [maximhq/bifrost](https://github.com/maximhq/bifrost) | 10,146 | Bifrost 的 TypeSafe provider 暴露独立 decision 操作并调用 System One。 |
| [CelestoAI/celesto](https://github.com/CelestoAI/celesto) | 2,220 | Celesto 的独立 PR 审查示例通过 Jev 执行结构化评估。 |
| [Kiln-AI/Kiln](https://github.com/Kiln-AI/Kiln) | 5,314 | Kiln 的 Python 库包含 TypeSafe System One HTTP 客户端及错误映射。 |
| [bastani-inc/atomic](https://github.com/bastani-inc/atomic) | 887 | Atomic AI 包包含 TypeSafe 原生决策适配器及多个 Jev 网关模型配置。 |
| [Knuckles92/OpenWhisper](https://github.com/Knuckles92/OpenWhisper) | 309 | OpenWhisper 仓库提供可选的 TypeSafe 实时探测与评估脚本。 |
| [latitude-dev/latitude-llm](https://github.com/latitude-dev/latitude-llm) | 4,763 | Latitude 的 Jev 影子决策 provider 支持单项及批量结构化判断。 |
| [smithersai/smithers](https://github.com/smithersai/smithers) | 453 | Smithers 的评估器通过 Vercel AI Gateway 请求 Jev 类型化判断。 |
| [fabric-runtime/pi-fabric](https://github.com/fabric-runtime/pi-fabric) | 351 | Pi Fabric 提供 Jev 请求客户端及 TypeSafe、OpenRouter、Vercel 等路由配置。 |
| [daveebbelaar/ai-cookbook](https://github.com/daveebbelaar/ai-cookbook) | 4,734 | AI Cookbook 的 Jev 教程代码演示 Choice、Score 和 Noul 请求。 |
| [autonomous-ai/openharness](https://github.com/autonomous-ai/openharness) | 1,558 | OpenHarness 的 Jev 路由客户端通过 OpenRouter 为任务选择会话、项目或代理。 |
| [vellum-ai/vellum-assistant](https://github.com/vellum-ai/vellum-assistant) | 1,517 | Vellum Assistant 的 TypeSafe provider 包含 Jev 认证校验与 System One 请求实现。 |
| [ThinkInAIXYZ/deepchat](https://github.com/ThinkInAIXYZ/deepchat) | 6,419 | DeepChat 提供 Jev 协议定义和实际 TypeSafe provider 请求路径。 |
| [awlevin/typesafe-computer-use](https://github.com/awlevin/typesafe-computer-use) | 1,316 | TypeSafe Computer Use 使用 Jev 从屏幕候选中选择操作，并检查填入的值。 |
| [langchain-ai/langchainjs](https://github.com/langchain-ai/langchainjs) | 18,380 | LangChain JavaScript 的 TypeSafeClassifier 实现类型化决策调用。 |
| [milind-soni/tiptour-macos](https://github.com/milind-soni/tiptour-macos) | 710 | TipTour macOS 含用于指针交互判断的 Jev 客户端。 |
| [zilliztech/vector-graph-rag](https://github.com/zilliztech/vector-graph-rag) | 341 | Vector Graph RAG 用 Jev 对关系和段落候选进行两阶段评分。 |
| [shhivv/third-hand](https://github.com/shhivv/third-hand) | 407 | Third Hand 用 Jev 将规划器给出的目标映射到屏幕元素。 |
| [uezo/aiavatarkit](https://github.com/uezo/aiavatarkit) | 709 | AIAvatarKit 的 Jev 话轮结束门控判断是否应继续等待用户讲话。 |
| [crmne/ruby_llm](https://github.com/crmne/ruby_llm) | 4,526 | RubyLLM 的 TypeSafe provider 通过 System One 协议连接 Jev 判断模型。 |
| [http4k/http4k](https://github.com/http4k/http4k) | 2,794 | http4k Connect 包含 TypeSafe System One 请求动作和 HTTP 客户端。 |
| [samuelfaj/distill](https://github.com/samuelfaj/distill) | 783 | Distill 工作区的 Rust Jev 客户端支持类型化请求、响应校验及调用方期限控制。 |
| [shhivv/arc-cua](https://github.com/shhivv/arc-cua) | 329 | ARC CUA 的 TypeSafe 策略把屏幕状态和候选动作交给 Jev。 |
| [realpython/materials](https://github.com/realpython/materials) | 5,231 | Real Python 材料仓库包含通过 SDK 请求 Jev Noul 判断的交互示例。 |
| [yielded-dev/agent](https://github.com/yielded-dev/agent) | 181 | Yielded Agent 的旅行规划示例通过 TypeSafe 决策模型选择代理模型配置。 |
| [onlyreadai/onlyread](https://github.com/onlyreadai/onlyread) | 106 | OnlyRead 扩展后台通过 Jev 兼容网关判断浏览器请求是否有写入行为。 |
| [shift-labs-ai/codemode](https://github.com/shift-labs-ai/codemode) | 171 | Codemode 的 TypeSafe 插件实现类型化评估请求及凭据调用封装。 |
| [ldbumble/taskuary](https://github.com/ldbumble/taskuary) | 155 | Taskuary 的 Jev 模块将任务与消息分流问题转换为概率判断。 |
| [irfndi/prism-liquidity-agent](https://github.com/irfndi/prism-liquidity-agent) | 136 | Prism 的 Jev 服务为流动性策略提供影子或建议性判断。 |
| [mrmps/classifier-dev](https://github.com/mrmps/classifier-dev) | 440 | Classifier Dev 的 Jev 实现支持批量输入分类及多种后端路由。 |
| [cognesy/instructor-php](https://github.com/cognesy/instructor-php) | 328 | Instructor PHP Polyglot 包含 TypeSafe 决策请求适配器。 |
| [QuentinCody/interlinked-cli](https://github.com/QuentinCody/interlinked-cli) | 185 | Interlinked CLI 的可选 Jev 客户端提供评分和编辑影子观察信号。 |
| [convex/convex-evals](https://github.com/convex/convex-evals) | 129 | Convex Evals 的决策评估 runner 支持通过 OpenRouter 调用 Jev。 |

## 每日发现：2026-12-01（main）

新增 Infinitary Apps（203★），目录共 332 项。它可通过 Jev 判断任务类型和标签，启用条件与回退行为见审核记录。已审阅固定版本源码，尚未实测。[审核与使用条件](docs/discovery/2026-12-01.md)

## 每日发现：2026-11-30（main）

新增 OS1 Her（105★），目录共 331 项。它将 Jev 接入语音话轮分流和界面选择。已审阅固定版本源码，尚未实测。[审核与使用条件](docs/discovery/2026-11-30.md)

## 每日发现：2026-11-29（main）

新增 Micdrop（101★）、npcpy（1,532★）和 CLM 的 T-Rex 对比示例（仓库 3,217★），目录共 330 项，涵盖语音分类、决策接口与仿真评估。均已审阅固定版本源码，尚未实测。[审核与使用条件](docs/discovery/2026-11-29.md)

## 每日发现：2026-11-28（main）

新增 Pots（103★，消息唤醒判定）与 Telegram Summary Bot（210★，广告审核），目录共 327 项。均已审阅固定版本源码，尚未实测；后者的目标群限制及删除、封禁行为见审核记录。[审核与使用条件](docs/discovery/2026-11-28.md)

## 每日发现：2026-11-27（main）

新增 OmniRoute（90,564★），目录共 325 项。它可使用 Jev 进行模型选择和请求路由，相关路径需要显式启用。已审阅固定版本源码，尚未实测。[审核与使用条件](docs/discovery/2026-11-27.md)

## 每日发现：2026-11-26（main）

新增 Karpo Browser（104★）、ccLoad（448★）和 Glean（876★），目录共 324 项，分别用于浏览器操作、动态推理强度和文章分类。均已审阅固定版本源码，尚未实测。[审核与使用条件](docs/discovery/2026-11-26.md)

## 每日发现：2026-11-25（main）

新增 RayTrace（110★），目录共 321 项。它将 Jev 接入代理运行记录，用于命令影响评估和候选原因排序。已审阅固定版本源码，尚未实测。[审核与使用条件](docs/discovery/2026-11-25.md)

## 每日发现：2026-11-24（main）

新增 Jev-Interaction（125★），目录共 320 项。它使用 Jev 判断语音会话中的回应、让出话轮与倾听反馈。已审阅固定版本源码，尚未实测。[审核与使用条件](docs/discovery/2026-11-24.md)

## 每日发现：2026-11-23（main）

本轮新增 4 项并完成 MineAgent 的恢复发布，目录共 319 项。以下项目均已审阅固定版本来源，尚未实测。

| 仓库 | Star | 核实用途 |
| --- | ---: | --- |
| [charlesdove977/claude-x-jev](https://github.com/charlesdove977/claude-x-jev) | 104 | Claude Code 工作流安装包，用 Jev 进行分类、检查、评分和队列分流，按置信度把需进一步判断的项目交给 Claude。 |
| [YT-Proteus-bot/MineAgent](https://github.com/YT-Proteus-bot/MineAgent) | 170 | MineAgent 的自带运行时可调用 Jev，意图识别模板使用 Choice、Noul 和 Score 判断输入意图、工具需求与处理工作量。框架原生代码生成器的默认意图节点另走普通 LLM 路径。 |
| [apolinario/decision-index](https://github.com/apolinario/decision-index) | 101 | 决策模型评测工具。文档列出 TypeSafe Jev 参考模型配置，其 HTTP 引擎可提交具名问题并记录模型来源与请求结果。 |
| [miquido/draive](https://github.com/miquido/draive) | 111 | Draive 的 System One 提供商可将类型化判断接入 Python 应用，默认使用 TypeSafe Jev，并把响应转为框架的决策结果。 |
| [dashiell-zhang/NetEngine](https://github.com/dashiell-zhang/NetEngine) | 391 | NetEngine 提供 .NET System One 决策客户端与业务服务，可配置 TypeSafe Jev，对同一份业务状态发起多个具名判断。 |

[审核与使用条件](docs/discovery/2026-11-23.md)

## 每日发现：2026-11-19（main）

新增 MineAgent（174★），目录共 315 项。它的意图节点模板可通过 Jev 判断输入意图、工具需求与工作量。已确认自带运行时的调用路径，框架原生生成器的默认意图节点使用普通 LLM。尚未实测。[审核与使用说明](docs/discovery/2026-11-19.md)

## 每日发现：2026-11-16（main）

本轮新增 3 项，目录共 314 项。

| 项目 | 类型 | Star | 核实用途 |
| --- | --- | ---: | --- |
| [tobi/qmd](https://github.com/tobi/qmd) | 可安装 Skill | 31,147 | QMD 可将检索到的 Markdown 候选片段交给 Jev，逐段询问与查询的相关性，再按返回的概率重排结果。 |
| [AkashPriyadarshii/jev-seo](https://github.com/AkashPriyadarshii/jev-seo) | 工具 | 102 | 这个 Rust CLI 可在 geo 命令中调用 Jev，评估页面被生成式搜索引用的可能性。输出是模型估计，低置信度时可不显示分数。 |
| [Dart-veider01/TradingAgents-crypto](https://github.com/Dart-veider01/TradingAgents-crypto) | 工具 | 140 | 这一 TradingAgents 衍生项目可用 Jev 过滤无关的 StockTwits 和 Reddit 帖子，并汇总相关帖子的看涨、看跌、中性和不确定立场。 |

三项均已核对固定版本源码，尚未实测。[审核与使用说明](docs/discovery/2026-11-16.md)

## 每日发现：2026-11-14（main）

本轮新增 4 项，目录共 311 项。两个 GPTaku 条目分别对应 Claude Code 和 Codex，表中 Star 数取自各自的市场仓库。

| 项目 | 类型 | Star | 核实用途 |
| --- | --- | ---: | --- |
| [INDXDev/jevlint](https://github.com/INDXDev/jevlint) | CLI 工具 | 109 | 按开发者选择的规则用 Jev 给源文件评分，并结合静态分析和 Git 变更情况，排列优先重构的文件。 |
| [fivetaku/gptaku_plugins](https://github.com/fivetaku/gptaku_plugins) | 插件市场 | 1,300 | Claude Code 插件市场以固定子模块分发 golla-jev。插件设计 Jev 判断问题，附带可调用 TypeSafe 的基准脚本。 |
| [deckflow/deckuse](https://github.com/deckflow/deckuse) | 可安装 Skill | 105 | Deckuse Skill 配合 CLI 编辑 PowerPoint 和 Word。可选的 find 命令使用 TypeSafe 给候选文档元素排序。 |
| [fivetaku/gptaku-plugins-codex](https://github.com/fivetaku/gptaku-plugins-codex) | 插件市场 | 130 | Codex 插件市场内含 golla-jev-codex。其 Skill 输出问题 JSON、文档预览和测试计划，随附的基准脚本可向 Jev 发起请求。 |

四项均已核对固定版本源码，尚未实测。[审核与使用说明](docs/discovery/2026-11-14.md)

## 每日发现：2026-11-13（main）

新增 **Calibrain Harness**（122★），目录共 **307 项**。这个金融测试工具可切换到 Jev，记录对永续合约行情的概率判断，再用后续行情检验预测。已核对固定提交的源码，尚未实测。[上游仓库](https://github.com/zadescoxp/calibrain-harness) · [使用条件与审核记录](docs/discovery/2026-11-13.md)

## 每日发现：2026-11-12（main）

本轮检索 396 个去重候选，新增 2 个独立外部工具，目录共 306 项。两项分别用于模拟器界面自动化和网页工具路由。

| 项目 | GitHub Star | 核实用途 |
| --- | ---: | --- |
| [cameroncooke/AXe](https://github.com/cameroncooke/AXe) | 2342 | AXe 的 axe agent 命令把模拟器前台应用的无障碍树与目标交给 Jev，每次选择一个操作。执行前再次读取界面，丢弃已过期的选择。 |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | 257 | WebRouter 的实验性 System One 路由器把查询和候选项作为 Choice 问题交给 Jev，根据返回的概率排序，为网页任务选择工具及服务商。 |

以上均为固定版本源码或上游文档审阅，尚未实测。可用市场 CLI 的 `list` 和 `show` 查看。[来源、使用条件与审核记录](docs/discovery/2026-11-12.md)

## 每日发现：2026-11-11（main）

本轮检索 394 个去重候选，新增 4 个独立外部工具，目录共 304 项。前三类运行时用途涉及岗位与表单匹配、Chrome 页面判断和模型路由。JevStyle 的关联仅限 2B v4 训练来源。

| 项目 | GitHub Star | 核实用途 |
| --- | ---: | --- |
| [qbeka/jev-job-search](https://github.com/qbeka/jev-job-search) | 347 | 求职工具通过 OpenRouter 调用 Jev 评估岗位匹配度，并把表单字段映射到个人资料。 |
| [Endokelp/Endoplexity](https://github.com/Endokelp/Endoplexity) | 336 | Chrome 浏览器工具可选用 Jev 判断页面操作。在 See 模式下，桥接服务可把截图发给 Jev 并据返回的边界框定位元素。 |
| [pardnchiu/Agenvoy](https://github.com/pardnchiu/Agenvoy) | 583 | Agenvoy 可以将 Jev 配置为决策模型，通过 Choice 问题识别任务类型和候选模型，辅助选择后续执行模型。 |
| [lawrence3699/jev-style](https://github.com/lawrence3699/jev-style) | 132 | 本地推理工具。作者披露 2B v4 的部分训练软标签由 TypeSafe Jev 1.14 公共 API 生成。此条目的 Jev 关联限于该版本的训练来源。 |

以上均为固定版本源码或上游文档审阅，尚未实测。可用市场 CLI 的 `list` 和 `show` 查看。[来源、使用条件与审核记录](docs/discovery/2026-11-11.md)

## 每日发现：2026-11-07（main）

本轮搜索 391 个去重候选，新增 **1 个外部工具**，目录共 **300 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-11-07.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [mu-zi-lee/magpie-our-free-model](https://github.com/mu-zi-lee/magpie-our-free-model) | 313 | Magpie 的 Our Free Model 插件把 Jev 标记为决策模型，经本地模型准入检查后向 OpenCode Zen 转发 System One 请求；固定实现与当前官方端点及认证说明存在差异，兼容性未实测。 |

该项返回 `install: null`，依赖 Magpie 宿主。固定实现仍使用旧 Zen 端点及访问方式，
与[当前官方说明](https://opencode.ai/docs/console/models/#jev)存在差异；实际兼容性和免费额度未验证。

## 每日发现：2026-11-06（main）

本轮搜索 390 个去重候选，新增 **1 个外部工具**，目录共 **299 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-11-06.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [zhuobichen/weflow-cli](https://github.com/zhuobichen/weflow-cli) | 151 | weflow-cli 的可配置原生 Jev 客户端用于公众号日报的主题、相关度和收录判断，并将概率与实际返回模型记录下来；默认端点路径与官方文档存在差异，需显式配置后另行验证。 |

该项返回 `install: null`。原生客户端默认地址缺少官方文档中的 `/v1` 路径段，需显式配置并另行验证；
聊天模型兼容分支不统一视为 Jev。本轮未访问微信数据或调用任何模型。

## 每日发现：2026-11-05（main）

本轮搜索 393 个去重候选，新增 **2 个外部工具**，目录共 **298 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-11-05.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [projectdiscovery/katana](https://github.com/projectdiscovery/katana) | 17,798 | Katana 的可选 Jev 判断器将爬取过程中的布尔、选择和评分问题发送到 TypeSafe 原生接口，供表单语义判断等流程使用。 |
| [antfu/ghfs](https://github.com/antfu/ghfs) | 279 | ghfs 通过 pi-ai 和 Vercel AI Gateway 调用 Jev，为仓库条目生成标签概率；建议先写入本地 add-labels 队列，再由后续执行流程应用。 |

两项均返回 `install: null`。Katana 的 Jev 提供商需显式启用；ghfs 的建议先进入本地队列，
后续执行才会修改远端标签。本轮未运行爬取、同步、模型请求或标签操作。

## 每日发现：2026-11-04（main）

本轮搜索 391 个去重候选，新增 **3 个外部工具**，目录共 **296 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-11-04.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [Parcha-ai/agentrun](https://github.com/Parcha-ai/agentrun) | 424 | AgentRun 的 Jev 适配器把结构化决策接到工作流 runJudge 接口，支持 TypeSafe 直连及显式 OpenRouter 路径，并保留概率和调用记录。 |
| [quietpublish/mardi-gras](https://github.com/quietpublish/mardi-gras) | 101 | Mardi Gras 的可选 Jev 判断器对任务快照提供辅助判断，并为命令或补丁审批显示风险建议；实际批准仍由界面和用户控制。 |
| [kyle-pena-nlp/jevchat](https://github.com/kyle-pena-nlp/jevchat) | 101 | jevchat 用 Jev 的 Choice 概率反复选择下一个符号或停止，再由本地代码采样拼接回复；这是实验性聊天模拟，不是 Jev 原生文本生成接口。 |

三项均返回 `install: null`。Mardi Gras 的远程判断需显式配置，审批回调只显示建议；
jevchat 未发现许可证，且通过重复选择符号拼接文本，其聊天质量和调用成本未验证。

## 每日发现：2026-11-03（main）

本轮搜索 389 个去重候选，新增 **2 个外部工具、1 个独立 Skill**，目录共 **293 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-11-03.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [delexw/motion-graphics-agent](https://github.com/delexw/motion-graphics-agent) | 127 | Motion Graphics Agent 在服务端用 Jev 评估视觉风格组合，再以 Choice 跨批次选择方向；视频规划、代码生成和渲染仍由其他模型及运行时负责。 |
| [nWave-ai/nWave](https://github.com/nWave-ai/nWave) | 632 | nWave 的 System One 知识型 Skill 自带 Python 客户端，将调用方提供的具名判断请求发给 TypeSafe，并验证和保留原始结果。 |
| [eas4ai/sudus](https://github.com/eas4ai/sudus) | 103 | Sudus 的可选 TypeSafe 评估器用五个 Score 问题衡量开发决策草案，再由代码计算组合结果、记录证据和建议。 |

两个工具均返回 `install: null`；nWave 提供固定提交的 Skill 发现指引，但上游标记为知识型技能。
nWave 的默认远程调用策略不构成本市场授权；Sudus 的 TypeSafe 评估默认关闭，具体边界见审核记录。

## 每日发现：2026-11-02（main）

本轮搜索 385 个去重候选，新增 **2 个外部工具**，目录共 **290 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-11-02.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [HelpCode-ai/anythingmcp](https://github.com/HelpCode-ai/anythingmcp) | 771 | AnythingMCP 的 Jev 连接器把 Noul、Choice、Score 和批量具名问题映射到 TypeSafe 官方 REST 接口，并通过实际 MCP 执行引擎返回结构化判断。 |
| [hasso5703/alzeo](https://github.com/hasso5703/alzeo) | 245 | Alzeo 的独立基准与协议对比脚本可显式调用 TypeSafe 托管 Jev，并与本地决策端点比较；本条登记评价入口，不把其本地 Qwen 模型视为 Jev。 |

两项均返回 `install: null`。AnythingMCP 的网关与 Alzeo 的测试运行时保持独立；
Alzeo 仅按托管 Jev 评价入口登记，本地兼容模型不等同于 Jev，历史成绩未复现。

## 每日发现：2026-11-01（main）

本轮搜索 385 个去重候选，新增 **4 个外部工具**，目录共 **288 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-11-01.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [higress-group/HiRoute](https://github.com/higress-group/HiRoute) | 367 | HiRoute 的可选 Jev 决策扩展通过 OpenRouter Decisions 接口调用 Jev，判断任务类别、难度和前一阶段表现，由扩展代码选择 regular 或 primary 模型组。 |
| [kennethwolters/litelm](https://github.com/kennethwolters/litelm) | 238 | LiteLM 为 TypeSafe Jev 提供同步 systemone 与异步 asystemone 原生决策接口，验证结构化请求和回答，保留提供商分布与可选用量。 |
| [future-agi/traceAI](https://github.com/future-agi/traceAI) | 265 | traceAI 的 TypeSafe Python 插桩为现有同步和异步 system_one 调用添加 OpenTelemetry 追踪，记录模型、结构化判断、用量与错误；自身不是新的模型客户端。 |
| [ellipsis-dev/blink](https://github.com/ellipsis-dev/blink) | 101 | Blink 使用 Jev Choice 为目录和文件名候选分配概率，再由代码分配多个 walker 沿文件树搜索；最终排名是到达文件的 walker 占比。 |

四项均返回 `install: null`。traceAI 默认采集请求与回答内容，Blink 未发现许可证声明；
各项数据范围、依赖、阈值和未测边界见审核记录。

## 每日发现：2026-10-31（main）

本轮搜索 380 个去重候选，新增 **2 个外部工具**，目录共 **284 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-31.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [osolmaz/switch](https://github.com/osolmaz/switch) | 311 | Switch 为决策模型提供有限步骤的任务循环，通过 pi-ai 的分类模型注册表调用 Jev，由代码定义问题、候选操作和状态转换。 |
| [pithings/advocaat](https://github.com/pithings/advocaat) | 101 | Advocaat 是 Jev 的 TypeScript 客户端封装，将模板问题和结构化状态组成一次 System One 请求，并把 Noul、Choice、Score 结果映射为调用方可用的值。 |

两项均返回 `install: null`，保持独立运行时。Switch 通过 pi-ai 调用选定模型；
Advocaat 的直连与网关分支分开记录，网关 confidence 的本地计算未实测。

## 每日发现：2026-10-30（main）

本轮搜索 378 个去重候选，新增 **2 个外部工具、1 个独立 Skill**，目录共 **282 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-30.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [antiburn/antiburn](https://github.com/antiburn/antiburn) | 213 | Antiburn 的可选模型检查通过 Jev 判断编码会话中的命名检查项；本地代码负责事件、启用状态、预算和结果记录。 |
| [duriantaco/skylos](https://github.com/duriantaco/skylos) | 857 | Skylos 的可选 Jev 死代码复核以 Choice 判断静态候选是否被引用，并区分 Jev 单独判断与不确定时交给 LLM 的流程。 |
| [OpenRouterTeam/skills](https://github.com/OpenRouterTeam/skills) | 309 | OpenRouter Decisions Skill 提供决策问题设计及 HTTP/SDK 调用脚本，参考示例明确使用 TypeSafe Jev，并从 OpenRouter 动态目录选择模型。 |

Antiburn 和 Skylos 返回 `install: null`；OpenRouter 条目提供固定提交的 Skill 发现命令，
但其仓库未发现许可证声明。模型检查需显式配置；源码、会话内容发送范围及自动修复边界见审核记录。

## 每日发现：2026-10-28（main）

本轮搜索 375 个去重候选，新增 **3 个外部工具**，目录共 **279 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-28.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [Jigsaw-Code/sensemaking-tools](https://github.com/Jigsaw-Code/sensemaking-tools) | 116 | Sensemaking 的可选 System One 路径可调用 TypeSafe Jev，对调查文本进行主题、观点归类及评级判断；生成式环节仍由其他模型完成。 |
| [lightsifter/sift-light](https://github.com/lightsifter/sift-light) | 102 | Sift Light 可用 Jev Choice 对混合搜索的代码候选片段分类与重排，区分实现、调用、文档、测试及无关内容，并报告未判断的候选。 |
| [lktiep/cortex-hub](https://github.com/lktiep/cortex-hub) | 105 | Cortex Hub 的可选 Jev 重排器对代码搜索候选集合提出 Choice 问题，按返回选项顺序重排结果；无凭据时保留原搜索路径。 |

三项均返回 `install: null`。Sensemaking 需显式配置 TypeSafe 托管地址；Sift Light 需同时开启
向量搜索与语义判断。Cortex 当前源码使用 Choice 排序，以源码为准而不沿用 README 的旧 Noul 描述。

## 每日发现：2026-10-27（main）

本轮搜索 368 个去重候选，新增 **2 个外部工具**，目录共 **276 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-27.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [nicobailon/pi-web-access](https://github.com/nicobailon/pi-web-access) | 1,715 | Pi Web Access 的可选离题检查可经 Pi 模型注册表调用 Jev，判断搜索回复与查询的相关性，并据此切换搜索提供商。 |
| [ZeroTang05/VideoAdGuard](https://github.com/ZeroTang05/VideoAdGuard) | 761 | VideoAdGuard 的 System One 路径通过官方 TypeSafe SDK 用 Noul 判断字幕是否属于广告，再由代码合并区间供浏览器跳过功能使用。 |

两项均返回 `install: null`。Pi 的离题检查需显式启用，MCP 路径不执行，检查失败时保留原响应。
VideoAdGuard 在浏览器侧发送字幕上下文；阈值、广告边界和跳过效果未测试。HealthJev 的本地 JevGate 不作为 TypeSafe 接入收录。

## 每日发现：2026-10-25（main）

本轮搜索 366 个去重候选，新增 **1 个外部金融工具**，目录共 **274 项**。
Star 为本次 GitHub API 快照；**只核实来源，未安装或运行上游功能。**
新条目可 list/show 查询，暂不加入模型路由；目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-25.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [arimanyus/warrenduffer](https://github.com/arimanyus/warrenduffer) | 101 | 印度股票日内交易应用，通过 TypeSafe 原生接口或 Vercel AI Gateway 调用 Jev，为分阶段候选排序提供判断；源码另含券商实盘执行与历史回放。 |

条目返回 `install: null`。该上游具有实盘下单功能，历史回放另用模拟执行器；回放选择 Jev 仍可能联网调用模型。
本轮未连接账户、获取实时行情、运行回放或下单，也未验证策略收益及风控效果。PaperJev 因文档与源码不一致未收录。

## 每日发现：2026-10-24（main）

本轮搜索 364 个去重候选，新增 **1 个外部 MCP 工具**，目录共 **273 项**。
Star 为本次 GitHub API 快照；**只核实来源，未安装或运行上游功能。**
新条目可 list/show 查询，暂不加入模型路由；目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-24.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [stabgan/openrouter-mcp-multimodal](https://github.com/stabgan/openrouter-mcp-multimodal) | 101 | OpenRouter MCP 服务的 decide 工具经 Decisions 端点调用 Jev，固定默认模型为 typesafe/jev-1.13，提供 Noul、Choice 和 Score 结构化判断。 |

条目返回 `install: null`，需按上游说明配置完整 MCP 服务。
只登记 `decide` 的 Jev 路径，不将该服务其他多模态工具或模型的能力归给 Jev；运行兼容性未实测。

## 每日发现：2026-10-23（main）

本轮搜索 361 个去重候选，新增 **1 个外部工具**，目录共 **272 项**。
Star 为本次 GitHub API 快照；**只核实来源，未安装或运行上游功能。**
新条目可 list/show 查询，暂不加入模型路由；目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-23.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [disler/pi-durable-news-agent](https://github.com/disler/pi-durable-news-agent) | 102 | 基于 pi-durable 的新闻工作流，通过 Jev 客户端完成相关新闻筛选、重要性及 Hype/Facts/Signal 评分，并保存结果与调用记录。 |

该工具返回 `install: null`。固定 HFS 命令使用 OpenRouter 格式模型名，切换 TypeSafe 后端前需核对配置。
本轮没有执行新闻抓取、定时任务或真实模型请求；不将上游费用、延迟和恢复主张当作本市场实测。

## 每日发现：2026-10-21（main）

本轮搜索 363 个去重候选，新增 **1 个工具和 1 个 Skill**，目录共 **271 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-21.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | 类型 | Star | 已核实的 Jev 用途 |
| --- | --- | ---: | --- |
| [RailtownAI/railtracks](https://github.com/RailtownAI/railtracks) | 工具 | 233 | Railtracks 通过 LiteLLM 的 TypeSafe 提供商调用 Jev，将类型化问题组织为可接入工作流的决策节点，并记录结果、用量及错误状态。 |
| [pedronauck/skills](https://github.com/pedronauck/skills) | Skill | 640 | Jev 工程开发 Skill，提供决策设计、状态构建、评估和发布指引；配套 Python 与 TypeScript 客户端可调用托管 TypeSafe，并附 POC 骨架。 |

Railtracks 返回 `install: null`；`jev-engineering` 的安装命令仅针对已核实的独立 Skill，不安装整个合集。
后者未识别许可证，且模型别名、价格和上游性能主张未验证；安装与执行状态仍为未测试。

## 每日发现：2026-10-20（main）

本轮搜索 360 个去重候选，新增 **2 个外部开发工具**，目录共 **269 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-20.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [embabel/embabel-agent](https://github.com/embabel/embabel-agent) | 4,525 | Embabel 的实验性 TypeSafe 模块通过共享 System One HTTP 客户端调用 Jev，为 JVM 应用提供分类、命题判断和评分决策服务。 |
| [rwjdk/agent-framework-toolkit](https://github.com/rwjdk/agent-framework-toolkit) | 101 | AgentFrameworkToolkit.Jev 以自身 HTTP 实现调用 TypeSafe，将文本与 Choice、Noul、Score 问题映射为 C# 类型化决策结果。 |

两项均返回 `install: null`。Embabel 保留上游实验性标记；C# 工具包要求显式指定模型，固定适配器只接收文本。
Valen 的组织迁移经仓库 ID 核对，仍是此前排除的本地模型项目。

## 每日发现：2026-10-19（main）

本轮搜索 361 个去重候选，新增 **3 个外部工具**，目录共 **267 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-19.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [memos-im/xianyu-slang-helper](https://github.com/memos-im/xianyu-slang-helper) | 135 | 闲鱼词典扩展的词典同步脚本通过 Jev Noul 复核候选暗语变体，按概率阈值过滤模板化噪音；Jev 接入位于维护工具链。 |
| [Zleap-AI/SAG](https://github.com/Zleap-AI/SAG) | 2,598 | SAG 知识库通过 zleap-sag 引擎接入 Jev，为召回及图扩展证据提供可选的 multi_jev 重排，并保留超时和回退状态。 |
| [leepokai/jev-guard](https://github.com/leepokai/jev-guard) | 101 | jev-guard 通过 Jev 评估编码代理的工具调用与外部内容，再由钩子策略映射为放行、询问或拒绝；兼容性和安全效果未实测。 |

三项均返回 `install: null`。闲鱼词典的 Jev 接入位于词典维护脚本，且许可证未识别。
SAG 需要单独启用重排策略；jev-guard 的 API 故障默认放行，固定版本的 Codex ask 分支只返回警告。
这些来源记录不代表经过安全认证或运行验证。

## 每日发现：2026-10-18（main）

本轮搜索 358 个去重候选，新增 **3 个外部工具**，目录共 **264 项**；另为已有 Codify 条目补充迁移别名。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-18.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [pollinations/pollinations](https://github.com/pollinations/pollinations) | 5,218 | Pollinations 为 Jev 提供结构化决策转发，当前配置经 OpenRouter 请求 typesafe/jev-1.13，并由网关处理答案与使用量。 |
| [temporal-community/temporal-agent-harness](https://github.com/temporal-community/temporal-agent-harness) | 101 | Temporal Agent Harness 通过 temporalio-typesafe 插件执行类型化 Jev 调用，并提供可选的工具调用评估器；结果由框架策略处理。 |
| [fazlerocks/jevmail](https://github.com/fazlerocks/jevmail) | 101 | Jevmail 经 Vercel AI Gateway 调用 Jev，为邮件分配类别、紧急度和个人邮件概率，并将结果及反馈存入本地 SQLite。 |

三项均返回 `install: null`。`Sidiora-Labs/hyperfide` 与已有 `Sidiora-Labs/codify` 仓库 ID 相同，只新增别名并保留原固定版本。
Jevmail 源码请求 `gmail.readonly`，分类结果存于本地；邮件状态仍会经模型网关处理，本轮没有连接任何邮箱。
Temporal 的模型评估不作为已验证的执行授权边界。

## 每日发现：2026-10-17（main）

本轮搜索 352 个去重候选，新增 **2 个外部工具**，目录共 **261 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-17.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [shcherbak-ai/contextgem](https://github.com/shcherbak-ai/contextgem) | 2,010 | ContextGem 经 LiteLLM Decisions 接口调用 Jev，从文本中筛选段落并判断布尔、标签和评分概念；开放式生成由 LLM 处理。 |
| [micytao/vllm-playground](https://github.com/micytao/vllm-playground) | 539 | vLLM Playground 的实验性决策沙箱支持远程 TypeSafe Jev，通过 System One 请求试验 Noul、Choice 与 Score；模拟和本地兼容模型路径单独区分。 |

`npm run jev -- show contextgem-jev`、`npm run jev -- show vllm-playground-jev` 可查看固定来源与使用条件。
两项均返回 `install: null`。ContextGem 经 LiteLLM 转发；Playground 的连接探测会调用模型，评价结果需区分 mock/live 及实际后端。
本轮未处理私人文档、启动容器或连接模型服务。

## 每日发现：2026-10-16（main）

本轮扩展为 7 类关键词检索，共 348 个去重候选，补录 **19 个外部工具**，目录共 **259 项**。
新增 `jev-latest` 与 `typesafe_sdk` 条件找到了此前检索未覆盖的 20 个候选；补录不表示仓库都在今天创建。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-16.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [duolahypercho/codex-router](https://github.com/duolahypercho/codex-router) | 3,940 | Codex Router 提供隐藏的 OpenRouter Jev Decisions 转发路由，保留专用结构化请求通道。 |
| [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) | 33,327 | AgentScope 的可选 JevClassifierModel 通过 TypeSafe SDK 执行类型化分类；与聊天生成及代理执行分开。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 111,381 | TradingAgents 的可选 Jev 层筛除与公司无关的社交帖，并统计剩余帖子的立场，供情绪分析器读取。 |
| [getzep/graphiti](https://github.com/getzep/graphiti) | 31,797 | Graphiti 将节点去重与边解析交给 Jev 的结构化判断；其他抽取和生成任务仍需其他模型。 |
| [agentjido/req_llm](https://github.com/agentjido/req_llm) | 597 | Elixir ReqLLM 提供 TypeSafe evaluate 接口，把状态和类型化问题发送到 System One，解析结构化结果。 |
| [CopilotKit/OpenIntelligentUI](https://github.com/CopilotKit/OpenIntelligentUI) | 3,220 | OpenIntelligentUI 使用 Jev 选择呈现方式与可视化类型，再由生成模型和 UI 组件产出内容。 |
| [skyfireitdiy/Jarvis](https://github.com/skyfireitdiy/Jarvis) | 145 | Jarvis 的 Jev 平台适配器将结构化评价请求发送到 TypeSafe，可用于规则或方法论候选选择。 |
| [kstevica/captain-claw](https://github.com/kstevica/captain-claw) | 168 | Captain Claw 提供 Jev 判断工具及原生 TypeSafe 客户端，供宿主提交状态和 Choice、Noul、Score 问题。 |
| [SREGym/SREGym](https://github.com/SREGym/SREGym) | 346 | SREGym 为诊断测试与提交提供可选 Jev 建议，将证据送入 TypeSafe 并记录类型化判断。 |
| [ksenxx/kiss_ai](https://github.com/ksenxx/kiss_ai) | 558 | KISS AI 通过 OpenRouter 的 Jev 决策后端支持任务分类和 decide 工具，把类型化判断与文本生成分开。 |
| [HarleyCoops/Math-To-Manim](https://github.com/HarleyCoops/Math-To-Manim) | 2,773 | Math-To-Manim 用独立 TypeSafe Jev 调用检查讲解和动画制作过程中的检查点，生成与渲染由其他组件负责。 |
| [DLYZZT/pi-desktop](https://github.com/DLYZZT/pi-desktop) | 270 | Pi Desktop 经 Pi 模型注册表调用 Jev 分类器，并在桌面层应用权限、取消和使用量记录。 |
| [moonlight-lupin/agent-skills](https://github.com/moonlight-lupin/agent-skills) | 101 | Hermes 的 skill-retrieval 插件可用 Jev 对 BM25 短名单重排，超时或错误时回退原排序。 |
| [VKirill/claude-lane-stack](https://github.com/VKirill/claude-lane-stack) | 122 | Claude Lane Stack 的判断模块可选择 TypeSafe Jev，为候选选择、差异审查和浏览器 QA 等流程提供结构化结果。 |
| [noperator/siftrank](https://github.com/noperator/siftrank) | 226 | SiftRank 的 Jev 提供商比较批次内条目对，再由排序算法组合概率得到顺序。 |
| [ash-project/ash_ai](https://github.com/ash-project/ash_ai) | 190 | Ash AI 的 evaluate 动作通过 ReqLLM 调用 Jev，把动作参数转成状态与类型化问题，再转换返回值。 |
| [lofcz/LLMTornado](https://github.com/lofcz/LLMTornado) | 645 | .NET LLMTornado 提供 TypeSafe Jev 决策接口，通过原生 System One 路径发送状态与类型化问题。 |
| [Raudaschl/rag-fusion](https://github.com/Raudaschl/rag-fusion) | 959 | RAG-Fusion 的评价代码使用 Jev 对检索候选作相关性判断与重排，并比较融合流程中的不同用法。 |
| [Oqura-ai/deepdoc](https://github.com/Oqura-ai/deepdoc) | 312 | DeepDoc 用 Jev 评价和重排知识库片段，并检查生成小节的证据缺口；报告文本仍由生成模型编写。 |

本轮均为完整工具、SDK 或依赖宿主的插件，`show` 返回 `install: null`。
`npm run jev -- show tradingagents-jev-screen`、`npm run jev -- show graphiti-jev` 可查看固定来源与配置条件。
TradingAgents 仅登记帖子筛选，未运行金融分析或交易；Codex Router 的隐藏 Decisions 路由不自动安装输出裁剪器。
上游阈值、准确率、成本节省、权限与安全主张均未在本市场实测。

## 每日发现：2026-10-15（main）

本轮搜索 323 个去重候选，新增 **2 个外部工具**，目录共 **240 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-15.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [emarco177/langchain-course](https://github.com/emarco177/langchain-course) | 1,719 | LangChain 课程的 System One 专题分支通过 langchain-typesafe 调用 Jev，演示类型化判断、模型路由和工具调用前的判断；只登记该专题代码。 |
| [StartLuxLabs/StartLux-Decision](https://github.com/StartLuxLabs/StartLux-Decision) | 406 | StartLux 仓库的国际象棋比较脚本分别调用本地模型与托管 Jev，从合法棋步候选中选招并记录结果；只登记该比较入口。 |

`npm run jev -- show langchain-course-jev`、`npm run jev -- show startlux-jev-chess-eval` 可查看固定来源与使用条件。
两项均返回 `install: null`。课程代码固定在 `project/system-one-models` 的真实提交，默认分支只提供发现入口；
StartLux 只登记托管 Jev 的棋局比较路径，不把其本地推理模型当作 Jev 服务。

## 每日发现：2026-10-14（main）

本轮搜索 323 个去重候选，新增 **2 个外部工具**，目录共 **238 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-14.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [theagentrouter/agent-router](https://github.com/theagentrouter/agent-router) | 2,223 | 基于 Envoy 的 AI 网关提供 TypeSafe System One 专用透传路径与 Jev 后端配置，保留类型化请求和响应，支持模型路由及使用量记录。 |
| [honwee/mynah](https://github.com/honwee/mynah) | 119 | 实时数字人系统的可选 instinct 层调用 Jev，从预制动作片段中选择表情或手势；对话、转写和视频生成由其他组件负责。 |

`npm run jev -- show agent-router-jev`、`npm run jev -- show mynah-jev` 可查看固定来源与使用条件。
两项均返回 `install: null`。Agent Router 的旧地址 `envoyproxy/ai-gateway` 已核对仓库 ID 并登记为别名。
本轮未部署网关、创建 Secret、接入数字人会话或调用模型。

## 每日发现：2026-10-13（main）

本轮搜索 324 个去重候选，新增 **4 个项目**（1 个 Skill、3 个工具），目录共 **236 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-13.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [AppitStudio/awesome-jev](https://github.com/AppitStudio/awesome-jev) | 102 | Skill | Jev 方案发现与开发指引，附带示例助手；仓库中的教学客户端可直接调用 TypeSafe，提供离线样例与显式启用的实时判断。 |
| [Kirakun0328/text-to-vrma](https://github.com/Kirakun0328/text-to-vrma) | 197 | 工具 | VRM 动作工具可调用 Jev 解析输入文本的情绪、视线和动作语义，作为规划及生成的辅助信息；Jev 不直接生成动画或动作文件。 |
| [paperseek/paperseek](https://github.com/paperseek/paperseek) | 201 | 工具 | 文献检索应用可在初筛阶段调用 TypeSafe Jev 对候选论文评分，再由代码融合排序并交给主模型处理最终子集。 |
| [Sev7eEn7/dsh-sieve](https://github.com/Sev7eEn7/dsh-sieve) | 107 | 工具 | DeepSeek Harness 上下文处理插件可使用 Jev 判断工具输出与上下文的保留、筛选和折叠，由插件规则消费结构化结果。 |

`npm run jev -- show awesome-jev-guide` 可查看固定版本的指引安装命令；示例助手还需完整 checkout 与 `--repo`。
三个工具返回 `install: null`。DSH Sieve 的 auto 配置可能使用现有 TypeSafe 凭据开始调用，需事先核对；
本轮未安装插件、运行示例或调用模型，历史上游评价不作为当前功能的实测结果。

## 每日发现：2026-10-12（main）

本轮搜索 319 个去重候选，新增 **6 个项目**（1 个 Skill、5 个工具），目录共 **232 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-12.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [NandhaKishorM/vegaml](https://github.com/NandhaKishorM/vegaml) | 166 | 工具 | VegaML 的对比评价 Notebook 提供可选的托管 Jev 客户端，在同组问题上记录类型化答案；本地 Vega 推理引擎本身与 Jev 服务分开。 |
| [zazencodes/zazencodes-season-3](https://github.com/zazencodes/zazencodes-season-3) | 117 | 工具 | 视频源码合集中的 Jev Python 示例子目录调用官方 SDK，以 Choice、Score 和 Noul 评价示例工单并生成分流记录；只登记这一子项目。 |
| [peterfriese/system-one-foundation-models](https://github.com/peterfriese/system-one-foundation-models) | 112 | Skill | 面向 Swift 的 Jev Foundation Models 开发指引；配套桥接 SDK 将受约束结构转换为类型化问题并调用托管 Jev，指引文件与 SDK 运行环境分别安装。 |
| [MiaoWuNYA/rikkahub-sillytavern-android](https://github.com/MiaoWuNYA/rikkahub-sillytavern-android) | 101 | 工具 | Android 聊天应用的可选 Jev 决策层通过 TypeSafe System One 筛选记忆，并向主模型提供 judge 工具；回答生成由其他模型承担。 |
| [henryklunaris/hey-jev](https://github.com/henryklunaris/hey-jev) | 110 | 工具 | macOS 语音助手将转写文本交给 Jev 选择类别与动作参数，再由本机代码执行命令；语音识别、语音合成和开放问答使用其他组件。 |
| [jmagly/aiwg](https://github.com/jmagly/aiwg) | 222 | 工具 | AIWG 的可选 decision-engine 插件通过原生 Jev 适配器发送有界判断，供 CLI/工作流消费类型化结果；未配置或不可用时返回回退状态。 |

`npm run jev -- show jev-foundation-models` 可查看固定版本的 Skill 指引安装命令；Swift SDK 与工具链需另配。
其余五个工具返回 `install: null`。VegaML 只登记可选 Jev 对比入口，ZazenCodes 只登记 Jev 示例子目录；
本轮未执行 Notebook、接入移动端或语音权限，也未安装 AIWG 插件。

## 每日发现：2026-10-11（main）

本轮搜索 316 个去重候选，新增 **4 个外部工具**，目录共 **226 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-11.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | 141 | Markdown 知识库在 CROW 模式下通过 Jev 的 Choice 与 Noul 判断文档归类、笔记匹配和检索候选；文本生成与文件写入由其他模型及代码负责。 |
| [Bodila51/grok-bot-jev](https://github.com/Bodila51/grok-bot-jev) | 102 | Grok Bot 的 Python 路由参考实现调用 TypeSafe SDK，返回缓存复用、停止重试、研究限额等建议；执行及权限判断仍由宿主处理。 |
| [danielgshea/jev-as-a-judge](https://github.com/danielgshea/jev-as-a-judge) | 102 | 智能体评价工具通过 langchain-typesafe 调用 Jev，评估天气助手结果的依据、工具行为、实用性和通过概率，并与其他评价模型比较。 |
| [turantekin/Parrot](https://github.com/turantekin/Parrot) | 101 | macOS 会议助手在可选的 Claude 模式中调用 Jev，用 Noul 判断候选文档是否回答问题及提示卡是否重复；语音转写和生成回答由其他组件承担。 |

`npm run jev -- show llm-wiki-v2`、`npm run jev -- show parrot-jev` 可查看固定来源与使用条件。
本轮均返回 `install: null`。Grok Bot 的模板需配合 Python 路由器；评价流程仍可能访问外部服务，
Parrot 的 Jev 功能会发送问题与候选片段。未导入私人文档、连接会议或运行上游评价。

## 每日发现：2026-10-10（main）

本轮搜索 311 个去重候选，新增 **1 个外部工具**，目录共 **222 项**。
Star 为本次 GitHub API 快照；候选按 `updated_at` 倒序核查。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-10.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [BingoWon/apple-rag-mcp](https://github.com/BingoWon/apple-rag-mcp) | 120 | Apple 文档与 WWDC 字幕检索服务，混合检索后调用 TypeSafe Jev 对候选片段作相关性评分，由代码排序并经 MCP 返回；调用失败时使用备用重排器。 |

`npm run jev -- show apple-rag-mcp` 可查看固定来源与使用条件，返回 `install: null`。
这是完整 MCP 服务，托管连接与自托管有不同配置要求；凭据只放在受保护的客户端配置或服务端环境变量中。
本轮没有连接服务、读取真实查询日志或复现上游评价，服务可用性与检索效果尚未验证。

## 每日发现：2026-10-09（main）

本轮搜索 313 个去重候选，新增 **4 个外部工具**，目录共 **221 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-09.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [Ying-Kai-Liao/jev-browser](https://github.com/Ying-Kai-Liao/jev-browser) | 104 | 独立浏览器库、CLI 和 MCP 服务由上层模型规划，调用 TypeSafe Jev 对页面状态与动作候选作有界判断，再由浏览器执行层操作。 |
| [JamesANZ/JevPromptShield](https://github.com/JamesANZ/JevPromptShield) | 202 | 提示与动作检查工具调用 Jev 生成风险判断，由代码策略映射为放行、询问或阻断；未验证防护效果或安全授权边界。 |
| [baalimago/clai](https://github.com/baalimago/clai) | 146 | 终端 AI 工具提供 Jev 原生 System One 评价后端，根据问题定义返回类型化答案，与普通聊天模型的生成路径分开。 |
| [Ingenimax/agent-sdk-go](https://github.com/Ingenimax/agent-sdk-go) | 634 | Go 智能体框架提供原生 TypeSafe Jev 客户端及代理路由组件，发送类型化问题并处理决策结果；生成任务由其他模型承担。 |

`npm run jev -- show jev-browser-ying`、`npm run jev -- show agent-sdk-go-jev` 可查看来源与运行条件。
本轮均返回 `install: null`。防护项目的模型分值与代码策略不视为已验证的安全效果；
本地开放模型、同名项目和托管 TypeSafe Jev 保持区分。

## 每日发现：2026-10-08（main）

本轮搜索 309 个去重候选，新增 **4 个项目**（1 个 Skill、3 个工具），目录共 **217 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-08.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [UditAkhourii/quicksilver](https://github.com/UditAkhourii/quicksilver) | 107 | Skill | 批量判断 Skill 附带 Node 脚本，通过 TypeSafe Jev 筛选、分类和排序文件或条目；生成、编辑与最终复核由宿主负责。 |
| [VectifyAI/jev-doc-search](https://github.com/VectifyAI/jev-doc-search) | 108 | 工具 | 长文档检索脚本通过 TypeSafe Jev 选择页面或 PageIndex 树节点，并用 Noul 检查候选内容；树构建与文档上传由独立服务处理。 |
| [finch-xu/cc-router](https://github.com/finch-xu/cc-router) | 271 | 工具 | 本地聚合网关提供独立 System One 通道及 TypeSafe 配置，通过 model-jev 转发原生决策请求；聊天接口与该通道分开。 |
| [nassim-arifette/jevgrep](https://github.com/nassim-arifette/jevgrep) | 101 | 工具 | 代码搜索 CLI/MCP 将获准外发的源码片段交给 Jev 评分，返回带位置的源片段；与已收录的其他同名项目分别记录。 |

`npm run jev -- show quicksilver` 可查看固定版本的 Skill 文件安装命令；凭据与运行环境需另配。
Quicksilver 的密钥只用环境变量或本地隐藏输入配置，不采用上游可选的聊天粘贴流程。
另三个工具返回 `install: null`；本轮 JevGrep 使用完整包名 `@nassim-arifette/jevgrep`，与既有同名来源区分。

## 每日发现：2026-10-06（main）

本轮搜索 302 个去重候选，新增 **2 个外部工具**，目录共 **213 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新面向 main，不包含在既有 v0.1.2 安装快照中；发布结果见本轮审核记录与提交历史。

[本轮审核记录](docs/discovery/2026-10-06.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [qybaihe/mu](https://github.com/qybaihe/mu) | 374 | 基于 pi 的编程智能体通过 Jev 对工具流程和上下文等问题作类型化判断，支持直接 TypeSafe 与网关；生成和执行仍由宿主流程处理。 |
| [nicobailon/surf-cli](https://github.com/nicobailon/surf-cli) | 632 | Chrome 控制 CLI 的显式语义命令通过官方 TypeSafe SDK 调用 Jev，用于页面目标判断和语义检查；普通浏览器操作与模型路径分开。 |

`npm run jev -- show mu-jev`、`npm run jev -- show surf-cli-jev` 可查看固定来源与依赖。
两个条目均返回 `install: null`。Surf 的 Jev 能力限定为显式语义路径；
mu 的托管判断、本地模型和生成式 judge 分开记录，未启动任何浏览器或智能体。

## 每日发现：2026-10-05（main）

本轮搜索 297 个去重候选，新增 **4 个外部工具**，目录共 **211 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-05.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [Sheltercosmo/jev4pg](https://github.com/Sheltercosmo/jev4pg) | 103 | PostgreSQL 语义工具通过 Jev 对筛选、提取、排序和查询计划作类型化判断，SQL 的构造与执行仍由代码负责。 |
| [luobosibing2/dsh-jev-plugin](https://github.com/luobosibing2/dsh-jev-plugin) | 115 | 原生 DSH 插件将选择、监督和工具输出等判断提交至配置的 Jev System One 端点；各功能按当前 main 范围分别启用，默认关闭。 |
| [AkashPriyadarshii/jev-curate](https://github.com/AkashPriyadarshii/jev-curate) | 101 | Rust/Python 数据筛选工具将 Parquet 或 JSONL 行按问题集提交给 TypeSafe Jev，用返回的 Choice、Score、Noul 答案筛选和评分。 |
| [nidhi-singh02/agent-router](https://github.com/nidhi-singh02/agent-router) | 103 | 智能体路由 CLI 通过 TypeSafe 从可用代理、模型与推理强度中作选择，再由本地代码启动工具；本市场未执行代理或改动账户配置。 |

`npm run jev -- show jev4pg`、`npm run jev -- show jev-curate` 可查看固定来源与依赖。
本轮均返回 `install: null`。DSH 插件的旧地址已确认为同一仓库并登记别名；
本地 basal 模型及其兼容协议不作为真实 Jev 接入收录，上游性能与收益类结果均未复现。

## 每日发现：2026-10-04（main）

本轮搜索 293 个去重候选，新增 **5 个项目**（4 个工具、1 个资源集合），目录共 **207 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-04.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [extend-hq/jevbox](https://github.com/extend-hq/jevbox) | 266 | 工具 | 文档库通过 Jev 搜索分类、文档与章节层级，并评价来源片段的可用性，供带来源引用的问答流程使用。 |
| [anteloc/ldraw-nova](https://github.com/anteloc/ldraw-nova) | 184 | 工具 | LDraw 建模工具调用独立 jev-rerank CLI，利用 Jev 为零件、模型和子模型描述重排序；几何检查由本地工具处理。 |
| [codegirl-007/jevlint](https://github.com/codegirl-007/jevlint) | 123 | 工具 | Go 代码检查工具用 Tree-sitter 提取代码单元，再通过 TypeSafe Jev 判断自然语言规则；检查结论仍需结合代码审阅。 |
| [datawhalechina/jev-cookbook](https://github.com/datawhalechina/jev-cookbook) | 132 | 资源集合 | 社区中文 Jev 教程与示例集合，包含实际 TypeSafe 评价适配器和 DSH 决策客户端；按学习资源收录，不作为独立 Skill。 |
| [PerryLink/jevcore](https://github.com/PerryLink/jevcore) | 102 | 工具 | 提供独立 Node 决策核心、DeepSeek Harness 插件和 MCP 接口；显式 live 模式通过官方 SDK 调用 Jev，默认 mock 与真实请求分开。 |

例如 `npm run jev -- show jevlint`、`npm run jev -- show datawhale-jev-cookbook` 可查看来源和依赖。
这些条目返回 `install: null`；教程不是独立 Skill，jevcore 默认 mock 也不代表真实模型实测。
LDraw 的外部重排序 CLI 需要另装，已记录所读源码版本及其未绑定到应用版本的限制。

## 每日发现：2026-10-03（main）

本轮搜索 285 个去重候选，新增 **6 个外部工具**，目录共 **202 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-03.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 16,818 | 代理工具的可选 Jev Auto 模式通过 TypeSafe 选择目标模型和推理强度；直连路由、本地兼容服务与 Jev 路径分别配置。 |
| [CharlesFeng0314/JEV_sees](https://github.com/CharlesFeng0314/JEV_sees) | 133 | 视觉前端把图像、视频或深度相机观察转换为状态，再通过官方 TypeSafe SDK 请求 Jev 判断；未验证视觉准确率或物理控制效果。 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 43,212 | 中转服务提供 TypeSafe API Key 账户及原生 System One 请求转发，保留 Jev 的非流式 JSON 结构。 |
| [can1357/jegrep](https://github.com/can1357/jegrep) | 103 | Rust 语义搜索 CLI 将代码候选交给 Jev 评价，支持 TypeSafe 直连和 OpenRouter，并允许显式限制提供商。 |
| [ruyianry/JevGym](https://github.com/ruyianry/JevGym) | 104 | 历史预测市场评价工具提供官方 TypeSafe Jev 后端，将固定时点的状态与问题用于概率评价；未验证收益或执行交易。 |
| [GhalebDweikat/winnow](https://github.com/GhalebDweikat/winnow) | 101 | 编程智能体插件用 Jev Noul 判断工具输出块的相关性，筛选进入上下文的内容并提供回读接口；生成式适配器是另一条路径。 |

例如 `npm run jev -- show jegrep`、`npm run jev -- show jev-sees` 可查看固定来源与依赖。
本轮均按完整工具登记，返回 `install: null`；winnow 的附带 Skill 不替代其运行时。
JevGym 只按历史评价工具收录，未验证收益或执行交易；JEV Sees 的本地视觉处理与远程 Jev 判断分开描述。

## 每日发现：2026-10-02（main）

本轮搜索 280 个去重候选，新增 **9 个外部工具**，目录共 **196 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-10-02.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) | 29,845 | Laya 的中文社区诊断脚本提供显式 Jev 后端，调用 TypeSafe 对固定场景作对照评价；只登记该入口，不把本地 Laya 模型当作 Jev。 |
| [zwliJay/jev-forge](https://github.com/zwliJay/jev-forge) | 112 | JevForge 的对照脚本向显式配置的决策端点提交 Jev 模型、状态和问题，并评价返回答案；本地训练模型是独立系统。 |
| [garrytan/gbrain-evals](https://github.com/garrytan/gbrain-evals) | 428 | 记忆系统评测工具可调用固定版本的外部 gbrain System One 运行时，对 Jev 决策环节进行配对评价；未复现上游成绩。 |
| [Avinash-jetwani/jevmem](https://github.com/Avinash-jetwani/jevmem) | 104 | 项目记忆 CLI 与智能体插件通过 TypeSafe SDK 调用 Jev，判断记忆保存、召回和规则相关性；本市场未启用其 hook。 |
| [openlayer-ai/jevals](https://github.com/openlayer-ai/jevals) | 102 | Python 评价库可将智能体轨迹的多个判断合并为 Jev 请求，并提供直接 TypeSafe 后端；本地兼容模型后端单独选择。 |
| [artemnovitckii/creator-lab](https://github.com/artemnovitckii/creator-lab) | 115 | 本地短视频研究应用获取公开素材并转写，再通过 TypeSafe Jev 分类脚本；样本表现比较不等于因果结论。 |
| [irzix/nestjs-agentic](https://github.com/irzix/nestjs-agentic) | 131 | NestJS 智能体框架的 Jev 包使用 TypeSafe SDK 判断工具调用、输出和评价问题，由应用策略处理允许、人工复核或拒绝。 |
| [Coding-Dev-Tools/engraphis](https://github.com/Coding-Dev-Tools/engraphis) | 174 | 记忆引擎提供可选 Jev 判断后端；显式 BYOK 路径直接请求 TypeSafe，默认本地判断及托管代理路径分别配置。 |
| [the-teacher/active_harness](https://github.com/the-teacher/active_harness) | 106 | Ruby/Rails 智能体框架通过 Vercel AI Gateway 的 System One 兼容端点请求 Jev，提交类型化问题并返回概率与答案。 |

`npm run jev -- show jevmem`、`npm run jev -- show jevals` 可查看固定来源与依赖。
本轮均按工具登记，返回 `install: null`。Laya 仅收录社区诊断脚本中的 Jev 对照入口；
gbrain 评价工具依赖的独立运行时提交另行固定，未把本地模型或保存结果当作实时测试。

## 每日发现：2026-09-30（main）

本轮搜索 267 个去重候选，新增 **8 个项目**（1 个 Skill 入口、7 个工具），目录共 **187 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-30.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [disler/ten-levels-of-jev](https://github.com/disler/ten-levels-of-jev) | 108 | Skill | 可移植 Jev 开发 Skill，附类型化决策客户端、示例与 cookbook；支持 TypeSafe 和 OpenRouter，应用代码保留执行控制。 |
| [christianmat/jev-pokemon](https://github.com/christianmat/jev-pokemon) | 106 | 工具 | 宝可梦红版控制程序从游戏状态构造候选动作，通过 Vercel AI Gateway 请求 Jev 选择；本市场未复现通关演示。 |
| [cobusgreyling/Jev](https://github.com/cobusgreyling/Jev) | 122 | 工具 | 社区 Jev 演示实验室及 CLI 提供智能家居、分类与路由示例，Python 客户端实际请求 TypeSafe System One。 |
| [ChetasLua/jevmeter](https://github.com/ChetasLua/jevmeter) | 103 | 工具 | 视频工具先转写音频，再请求 Jev 对句子作 Noul 判断并生成评分叠层；这些概率不是事实核查结论。 |
| [santtiago49/system-design-trainer](https://github.com/santtiago49/system-design-trainer) | 107 | 工具 | 系统设计练习白板使用 Jev 分类组件并评价设计，容量计算由代码处理；未配置凭据时使用带标识的 mock。 |
| [gustavoeenriquez/MakerAi](https://github.com/gustavoeenriquez/MakerAi) | 209 | 工具 | Delphi AI 框架提供 TAiJev 客户端及类型化决策组件，可接入工具分派、路由和评价；模型判断不是安全授权。 |
| [sausheong/invadersapp](https://github.com/sausheong/invadersapp) | 198 | 工具 | 太空侵略者游戏可选编译 Jev 自动控制器，由代码预测状态、Jev 选择位置及开火选项，再由本地代码执行。 |
| [ahyatt/llm](https://github.com/ahyatt/llm) | 388 | 工具 | Emacs llm 包增加 TypeSafe 决策提供商，将类型化问题发送至 Jev；托管 TypeSafe 与本地兼容服务可分别配置。 |

`npm run jev -- show hyper-jev` 可查看固定版本的 Skill 安装命令；文件安装不代表依赖和凭据已配置。
`npm run jev -- show jev-pokemon` 与 `npm run jev -- show emacs-llm-typesafe` 可查看工具来源和使用条件。
JevMeter 的概率叠层不是事实核查；游戏成绩、成本、延迟和其他上游指标均未在本市场复现。

## 每日发现：2026-09-29（main）

本轮搜索 252 个去重候选，新增 **9 个项目**（3 个 Skill 入口、6 个工具），目录共 **179 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-29.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [Sidiora-Labs/codify](https://github.com/Sidiora-Labs/codify) | 105 | 工具 | 编程工作流通过 OpenRouter 调用 Jev，辅助记忆分类和失败检查分析；模型判断不替代代码中的检查结果。 |
| [aaddrick/building-with-typesafe-jev](https://github.com/aaddrick/building-with-typesafe-jev) | 113 | Skill | 社区 TypeSafe 开发 Skill，提供类型化问题、判断组合与 SDK 示例；属于开发指引，不是独立模型服务。 |
| [alisaitteke/photoshop-mcp](https://github.com/alisaitteke/photoshop-mcp) | 532 | 工具 | Photoshop MCP 的可选 Jev 路由先判断编辑请求，选择直接执行单步命令或交给生成模型规划。 |
| [JunMa11/MedJev](https://github.com/JunMa11/MedJev) | 102 | 工具 | 本地医学变量提取模型提供可选托管 TypeSafe Jev 对照脚本；仅登记该评价入口，未验证临床效果。 |
| [mizchi/jev-lint](https://github.com/mizchi/jev-lint) | 109 | Skill | 语义检查 Skill 与独立 CLI 先用 ast-grep 选择代码，再调用 Jev 判断自然语言规则，并支持阈值校准。 |
| [timrogers/formanator](https://github.com/timrogers/formanator) | 101 | 工具 | 费用申报 CLI 提供 Jev 福利与费用类别选择器，基于商户、描述和有效类别作选择；未提交任何申报。 |
| [qkal/Canny](https://github.com/qkal/Canny) | 104 | 工具 | 编程智能体检查工具用可选 Jev Noul 判断完成声明和规则偏离，结合本地检查记录给出提示与完成门槛。 |
| [egma-ai/jev-code-reviewer](https://github.com/egma-ai/jev-code-reviewer) | 102 | Skill | PR 审阅 Skill 调用独立 CLI，用 Jev 分类审阅优先级与风险，再由生成模型提供解释和浏览器审阅卡片。 |
| [w3cj/jev-chat](https://github.com/w3cj/jev-chat) | 103 | 工具 | 聊天应用由 Jev 选择工具及已有文本候选，服务端代码执行流程并组织回复；Jev 不生成自由文本。 |

`npm run jev -- show building-with-typesafe-jev`、`npm run jev -- show jev-lint` 和
`npm run jev -- show jev-reviewer` 可查看固定版本的 Skill 安装命令；CLI 与浏览器扩展需另配。
MedJev 仅按托管 Jev 对照评价入口收录，不把其本地模型或临床指标标为已验证。
已通过 GitHub 仓库 ID 确认 `uehaj/jev-semgrep` 更名为 `uehaj/sys1grep`，补充别名而不重复入库。

## 每日发现：2026-09-28（main）

本轮搜索 238 个去重候选，新增 **10 个项目**（2 个 Skill 入口、8 个工具），目录共 **170 项**。
Star 为本次 GitHub API 快照；新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-28.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [PouriaRouzrokh/LatteReview](https://github.com/PouriaRouzrokh/LatteReview) | 121 | 工具 | 文献筛选库通过 SystemOneProvider 调用 Jev，对标题、摘要及评分问题返回类型化判断，并可接入混合审阅流程。 |
| [virajbhartiya/laya-vs-jev](https://github.com/virajbhartiya/laya-vs-jev) | 102 | 工具 | 对照演示让本地 Laya 与托管 TypeSafe Jev 操作同一游戏环境，包含真实 Jev 请求入口；未复现上游指标。 |
| [imikerussell/beebots](https://github.com/imikerussell/beebots) | 146 | 工具 | OKX 交易演示使用 TypeSafe SDK 请求 Jev 选择有界动作，上游默认纸上交易；本市场未连接交易账户。 |
| [socai-io/jev-social](https://github.com/socai-io/jev-social) | 102 | Skill | 社交媒体研究应用的 Skill 入口调用 Jev 选择有界操作，再由独立 socai CLI 执行并返回来源证据。 |
| [statelyai/agent](https://github.com/statelyai/agent) | 464 | 工具 | 框架官方集成文档演示在 XState actor 中通过 AI SDK 调用 Jev 判断；这是集成示例，不是内置 Jev 后端。 |
| [libingzheren/Jev-Mem](https://github.com/libingzheren/Jev-Mem) | 105 | 工具 | 智能体记忆框架使用 TypeSafe Jev 判断记忆写入、关系及检索控制，将记忆管理与回答生成分开。 |
| [savka777/jev-use](https://github.com/savka777/jev-use) | 103 | 工具 | macOS 应用从辅助功能树生成屏幕控件候选，由 TypeSafe Jev 选择目标；支持语音和文字入口。 |
| [magnus919/agent-skills](https://github.com/magnus919/agent-skills) | 101 | Skill | System One 开发 Skill 提供 Jev 集成、评价和故障诊断指引，并包含默认离线、显式开启真实调用的示例脚本。 |
| [shengjidaguai-china/goutoujunshi-jev-chat](https://github.com/shengjidaguai-china/goutoujunshi-jev-chat) | 104 | 工具 | 聊天辅助应用的 Mac 实现提供可选 TypeSafe Jev 策略判断层；其他平台的完成范围按上游说明分别确认。 |
| [kevinbadi/jev-voice](https://github.com/kevinbadi/jev-voice) | 101 | 工具 | Mac 语音助手用本地 whisper.cpp 转写，再请求 TypeSafe Jev 选择命令与参数，由本地代码执行动作。 |

`npm run jev -- show system-one` 和 `npm run jev -- show jev-social` 可查看按真实 Skill 名称生成的安装命令。
安装文件不代表依赖或账号已配置。Jev Social 的 Skill 与固定 CLI 版本分别记录；Stately 条目明确为官方集成示例。

## 每日发现：2026-09-27（main）

本轮搜索 228 个去重候选，新增 **9 个外部工具**，目录现有 **160 项**。
以下 Star 为本次 GitHub API 快照，新增项按 `updated_at` 倒序排列。
**来源已核实，运行未实测。** 新条目可 list/show 查询，暂不加入模型路由。
更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-27.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [dzhng/jevgrep](https://github.com/dzhng/jevgrep) | 191 | 代码检索 CLI 调用 Jev 评价文件和源码上下文的相关性，支持配置不同提供商。 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 40,134 | 智能体平台通过 TinyHumans System One 代理请求 Jev，进行工具检索排序和浏览器步骤判断。 |
| [PerpetualSoftware/pad](https://github.com/PerpetualSoftware/pad) | 182 | 项目管理工具提供默认关闭的 TypeSafe 决策后端，可对项目条目和工作手册匹配作类型化判断。 |
| [getanyapi-com/lurk](https://github.com/getanyapi-com/lurk) | 101 | 公开 Reddit 研究工具通过 Jev 评价标题、帖子和评论的相关性，支持 OpenRouter 和 Vercel Gateway。 |
| [ThinkFlowLab/system1-agents](https://github.com/ThinkFlowLab/system1-agents) | 122 | 多场景智能体框架提供 Jev 决策后端，覆盖浏览器、桌面和模拟任务；本地模型后端另行选择。 |
| [YUTA-fywoo/jev-gui-delegate](https://github.com/YUTA-fywoo/jev-gui-delegate) | 131 | Windows 与 Chrome GUI 委派原型在确定性步骤需要语义选择时调用 TypeSafe Jev，按任务契约检查结果。 |
| [rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow) | 2,885 | 编程工作流提供可选 Jev 分类器，产生纠错与风险提示；分类器不授予或拒绝工具执行权限。 |
| [softwaremill/sttp-ai](https://github.com/softwaremill/sttp-ai) | 102 | Scala 工具包提供 Jev 类型化请求客户端，支持 System One 问题及响应解码。 |
| [trungdq88/youtube-sponsor-detection](https://github.com/trungdq88/youtube-sponsor-detection) | 105 | 浏览器扩展和网页应用将字幕或音频转写文本交给 Jev 判断赞助片段，时间戳与跳过动作由代码处理。 |

例如 `npm run jev -- show jevgrep`、`npm run jev -- show jev-gui-delegate` 可查看固定来源与依赖。
本轮按完整工具、框架或应用登记，均返回 `install: null`；不会虚构独立 Skill 安装器。

## 每日发现：2026-09-26（main）

关键词搜索得到 217 个去重候选，沿来源链接补核 1 个，共检查 218 个候选。
新增 **7 个项目**（1 个 Skill、6 个工具），目录现有 **151 项**。
以下按本次 GitHub API 的 `updated_at` 倒序列出；Star 是检查快照。
**只核实来源，未运行上游功能。** 新条目可 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-26.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [trycua/cua](https://github.com/trycua/cua) | 26,420 | 工具 | Cua Driver 的独立示例提供 Python 和 TypeScript TypeSafe 适配器，由 Jev 选择有界浏览器动作。 |
| [AgriciDaniel/jev-seo](https://github.com/AgriciDaniel/jev-seo) | 131 | Skill | 独立 SEO 审计 Skill 和 CLI 将页面内容交给 Jev 作类型化判断，再由代码评分并生成报告。 |
| [codejunkie99/keel](https://github.com/codejunkie99/keel) | 204 | 工具 | macOS 编程工作区提供可选托管 Jev 路由选择器；本地 Laya 与 Jev 是不同决策后端。 |
| [keltokhy/jgrep](https://github.com/keltokhy/jgrep) | 101 | 工具 | 语义 grep CLI 通过 JevKit runtime 把文本候选转换为 Noul 问题，支持 TypeSafe Jev 与其他可配置后端。 |
| [LLPhant/LLPhant](https://github.com/LLPhant/LLPhant) | 1,711 | 工具 | PHP AI 框架提供 JevClassifier，向 TypeSafe 发出 Noul、Choice 和 Score 类型化分类请求。 |
| [merijjeyn/jive](https://github.com/merijjeyn/jive) | 124 | 工具 | 终端编程智能体把工具调用和 Jev 判断组合成可执行任务图，提供 TypeSafe 请求客户端。 |
| [michaelswissa/jevry](https://github.com/michaelswissa/jevry) | 102 | 工具 | 桌面浏览器使用 Jev 的类型化请求选择操作，生成模型负责规划；页面动作由 Chromium 执行。 |

`show jev-seo` 提供按已核实 Skill 名称生成的固定提交安装命令；上游依赖仍需另装。
Cua 条目只对应其 `jev-use` 示例。已收录的 `itsmostafa/typesafe-mcp` 改名为
`itsmostafa/system-one-connector`，仓库 ID 相同，补充别名而不重复增加条目。

## 每日发现：2026-09-25（main）

本轮搜索 206 个去重候选，新增 **7 个外部项目**：5 个工具、1 个教程集合、1 个独立 Skill。
目录现有 **144 项**。Star 为本次 GitHub API 快照，新增项按 `updated_at` 倒序排列。
**来源已核实，运行未实测。** 新条目可 list/show 查询，暂不加入模型路由。
更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-25.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [szczyglis-dev/py-gpt](https://github.com/szczyglis-dev/py-gpt) | 1,941 | 工具 | 桌面 AI 助手包含 Jev 内联插件，将结构化状态交给 TypeSafe 作分类、选择、验证和评分。 |
| [NanmiCoder/jev-arena](https://github.com/NanmiCoder/jev-arena) | 101 | 工具 | 评论标注评价应用通过 OpenRouter 调用 Jev，并可与聊天模型比较结果；未复现上游速度、成本或准确率。 |
| [YaoApp/yao](https://github.com/YaoApp/yao) | 8,006 | 工具 | Yao Agents 内置类型化决策连接器，预设中配置 TypeSafe Jev，可供智能体和决策工具调用。 |
| [olsenbrands/fable-foreman](https://github.com/olsenbrands/fable-foreman) | 141 | 工具 | Claude 编排工具包可选使用 Jev 对审查发现和任务信息分流；完整使用还依赖仓库内的智能体定义。 |
| [agent-labs-dev/fastbrowse](https://github.com/agent-labs-dev/fastbrowse) | 101 | 工具 | 浏览器智能体通过 Jev 从页面控件候选中选择操作，由独立语言模型规划与读取页面。 |
| [MARKTECHPOST-AI-MEDIA-INC/AI-Agents-Projects-Tutorials](https://github.com/MARKTECHPOST-AI-MEDIA-INC/AI-Agents-Projects-Tutorials) | 2,908 | 教程集合 | 开发教程集合包含 TypeSafe SDK 实际请求代码，演示 Choice、Noul、Score、异步调用与类型化结果处理。 |
| [openqa-cn/jev-browser](https://github.com/openqa-cn/jev-browser) | 104 | Skill | 独立浏览器 Skill 使用 Jev 选择页面索引中的控件，并提供 Playwright 回放、目标执行和用例生成入口。 |

`npm run jev -- show codexqa-jev-browser` 可查看与已核实 Skill 名称匹配的固定提交安装命令；
运行还需上游 npm 依赖与浏览器。Fable Foreman 需要 Skill 和外层 agent 定义一起安装，
按工具包登记，`show fable-foreman` 返回上游说明及 `install: null`。

## 每日发现：2026-09-24（main）

本轮搜索 197 个去重候选，新增 **9 个外部工具**，目录总数为 **137 项**。
以下 Star 为本次 GitHub API 快照，新增项按 `updated_at` 倒序排列。
**仅完成来源核实，未安装或运行上游代码。** 新项目可通过 list/show 查询，暂不加入模型路由。
目录更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-24.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [anishfn/shapeshift](https://github.com/anishfn/shapeshift) | 404 | 交互界面演示通过 Jev 对输入意图作类型化判断，再由确定性代码选择界面卡片和计算参数。 |
| [Alex314618-create/JevRev](https://github.com/Alex314618-create/JevRev) | 213 | 智能体工作流工具提供云端 Jev 判断，用于方案筛选、产物证据复核和会话观察；另有回放模式。 |
| [jexp/neo4jev](https://github.com/jexp/neo4jev) | 123 | Neo4j 图导航演示使用 TypeSafe SDK 在相邻关系候选中选择下一步，并进行有界图搜索。 |
| [Liyucheng1997/332_lab-jev-chat](https://github.com/Liyucheng1997/332_lab-jev-chat) | 113 | 仓库的独立 Windows 模块将 UI Automation 或本机 OCR 取得的聊天文本交给 Jev 判断，再可选生成候选回复。 |
| [reticlehq/reticle](https://github.com/reticlehq/reticle) | 827 | 应用验证工具提供 Jev 页面探索驱动，从代码列举的 DOM 动作候选中选择下一步；支持直连与平台代理。 |
| [fstandhartinger/jevbench](https://github.com/fstandhartinger/jevbench) | 105 | 类型化决策模型评价工具包含 TypeSafe Jev 原生 API 适配器；未在本市场运行或复现上游榜单。 |
| [2FastLabs/agent-squad](https://github.com/2FastLabs/agent-squad) | 7,770 | 多智能体框架在 Python 和 TypeScript 中提供 JevClassifier，用类型化 Choice 请求选择目标智能体。 |
| [yunzeforbetter/CastFlow](https://github.com/yunzeforbetter/CastFlow) | 109 | 开发框架提供默认关闭的 Jev 模块分类器，仅对结构规则无法判断的候选模块请求模型判断。 |
| [sonnylazuardi/superterminal](https://github.com/sonnylazuardi/superterminal) | 101 | 终端应用提供可选 Jev 自然语言面板检索，将查询与候选行交给 TypeSafe 或 OpenCode Zen 的 Jev 后端排序。 |

例如 `npm run jev -- show neo4jev`、`npm run jev -- show agent-squad-jev` 可查看具体提交与上游用法。
本轮均为独立工具、框架或应用，`install: null`；不会生成虚构的 Skill 安装命令。

## 每日发现：2026-09-23（main）

本轮搜索 185 个去重候选，98 个已有条目或来源；新增 **23 个外部工具**，市场共 **128 项**。
Star 为本次 GitHub API 检查快照，新增项按 `updated_at` 倒序排列。
**只核实来源，未安装或运行上游代码。** 新增项可通过 list/show 查询，暂不加入模型路由。
以下更新位于 main，不包含在既有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-23.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 已核实的 Jev 用途 |
| --- | ---: | --- |
| [monteduro/killmyidea](https://github.com/monteduro/killmyidea) | 102 | 创业想法评价演示将多个评分问题交给 Jev，再由代码计算综合分和分类结果。 |
| [jev-chat/jev-chat-jarvis-mac](https://github.com/jev-chat/jev-chat-jarvis-mac) | 173 | macOS 聊天辅助工具提供可选云端 Jev 判断层；默认本地模型与云端 Jev 是不同后端。 |
| [miuuyy/Astra-Ares](https://github.com/miuuyy/Astra-Ares) | 145 | Codex 辅助路由工具使用 Jev 判断有界任务状态，选择后续模型调用的思考深度。 |
| [ipenywis/laya-ultrafast](https://github.com/ipenywis/laya-ultrafast) | 114 | 浏览器工具默认使用本地 Laya，同时保留上游 TypeSafe Jev 云端决策模式。 |
| [Devin-AXIS/jev-dsh-decision](https://github.com/Devin-AXIS/jev-dsh-decision) | 111 | Agent Harness 插件通过 Jev 选择工具、Skill 和任务负责人，并提供结构化质量判断。 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 7,509 | 办公套件的文件搜索可选将检索候选发送给 TypeSafe Jev 进行相关性重排。 |
| [vinilana/jev-gateway](https://github.com/vinilana/jev-gateway) | 175 | 编程智能体网关调用 Jev 辅助工具选择，支持 TypeSafe 直连及独立网关凭据。 |
| [Horace-Maxwell/horosa-skill](https://github.com/Horace-Maxwell/horosa-skill) | 419 | 术数工具集提供默认关闭的 Jev 决策层，用于有界技法路由等判断；不验证术数结论。 |
| [jev-chat/jev-chat-windows](https://github.com/jev-chat/jev-chat-windows) | 252 | Windows 聊天辅助工具对本地 OCR 文本调用 Jev 判断意图和情绪，提供候选回复。 |
| [Zefan-Cai/Open-Jev](https://github.com/Zefan-Cai/Open-Jev) | 205 | 本地替代模型仓库包含调用 TypeSafe 官方 Jev API 的延迟比较脚本；仅登记该评价入口。 |
| [dorkitude/webctl](https://github.com/dorkitude/webctl) | 120 | 搜索 CLI 使用 Jev 筛选搜索结果、判断重复项，并可对网页文本片段评分。 |
| [HarnessRouter/SystemOneHarness](https://github.com/HarnessRouter/SystemOneHarness) | 102 | 将有界环境动作转成类型化问题的智能体循环，提供 TypeSafe 和 OpenRouter Jev 后端。 |
| [wdobry/laya-playground](https://github.com/wdobry/laya-playground) | 125 | 本地 Laya 演示项目包含真实调用 Jev 的对照评价脚本；未复现上游基准结果。 |
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | 18,398 | 评价框架包含 TypeSafe System One 模型适配器和 JevEval 指标，支持同步与异步 SDK 请求。 |
| [supercorp-ai/supercov](https://github.com/supercorp-ai/supercov) | 105 | 代码质量与测试覆盖工具使用 Jev 对源码评分，辅助选择待测试或重构位置。 |
| [TianyuCodings/JevHarness](https://github.com/TianyuCodings/JevHarness) | 141 | 由生成模型编写任务专用执行框架，再通过 Jev 的类型化调用做运行时判断，支持轨迹评价。 |
| [aowang-ai/jev-trade](https://github.com/aowang-ai/jev-trade) | 109 | Hyperliquid 交易项目使用 TypeSafe SDK 请求 Jev 判断买入、卖出或持有；本市场未接账户或下单。 |
| [davide-desio-eleva/kirograph](https://github.com/davide-desio-eleva/kirograph) | 151 | 代码知识图谱工具可选使用 Jev 判断记忆关系、Wiki 矛盾与认证特征。 |
| [ENTERPILOT/GoModel](https://github.com/ENTERPILOT/GoModel) | 1,180 | Go AI 网关实现原生 System One 透传，可连接 TypeSafe Jev；本地兼容服务单独配置。 |
| [sdras/jev-webmcp-extension](https://github.com/sdras/jev-webmcp-extension) | 101 | Chrome 扩展让 Jev 根据页面 WebMCP 工具定义选择工具并填充候选参数。 |
| [CTNicholas/jev-workflow-builder](https://github.com/CTNicholas/jev-workflow-builder) | 132 | 基于 Liveblocks 的多人工作流编辑演示，将 Jev 类型化判断与生成模型节点组合。 |
| [mrnugget/jev-shell-history](https://github.com/mrnugget/jev-shell-history) | 101 | zsh 自动建议插件使用 Jev 对历史命令候选排序，启用时会向提供商提交相关上下文。 |
| [umputun/tg-spam](https://github.com/umputun/tg-spam) | 446 | Telegram 反垃圾工具提供可选 Jev 判断后端，由本地阈值将概率转成分类结果。 |

例如 `npm run jev -- show genoffice`、`npm run jev -- show deepeval-jev` 可查看固定提交与使用来源。
本轮均为独立工具或依赖专属运行时的插件，`install: null`；不会将它们当成单独 Skill 安装。

已收录的 Android 项目 `Finderchangchang/jev-chat-JARVIS` 迁移为 `jev-chat/jev-chat-jarvis`；
当前 GitHub 仓库 ID 相同，已登记 `repositoryAliases`，不重复增加条目。

## 每日发现：2026-09-22（main）

本轮搜索 146 个去重候选，其中 72 个已登记来源；复核其余 74 个，新增 **27 个外部项目**。
以下按本次 GitHub API 的 `updated_at` 倒序列出，Star 为本次检查快照。
**只完成来源核实，未安装或运行上游代码。** 新条目可通过 list/show 查询，暂不加入模型路由。
更新位于 main，不包含在现有 v0.1.2 安装快照中。

[本轮审核记录](docs/discovery/2026-09-22.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [Finderchangchang/jev-chat-JARVIS](https://github.com/Finderchangchang/jev-chat-JARVIS) | 942 | 工具 | Android 聊天辅助应用通过 OpenRouter 调用 Jev，对聊天文本分类并排列候选回复。 |
| [dealerdefi/Jevmind](https://github.com/dealerdefi/Jevmind) | 164 | 工具 | CLI 和 MCP 工具集提供可选 Jev HTTP 判断后端；上游标注该适配器仅做过模拟传输测试。 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 2,260 | 工具 | 搜索服务可选将检索结果文本发送给 Jev 评分和重排；本地兼容模型是独立后端。 |
| [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) | 11,565 | 工具 | 可观测性平台通过 OpenInference 插桩接收 TypeSafe System One 调用追踪；官方文档提供实际 SDK 接入示例。 |
| [jerryjliu/docjev](https://github.com/jerryjliu/docjev) | 192 | 工具 | 本地文档解析后使用 Jev 判断文档类别和拆分边界，提供 Python 库、CLI 与本地应用。 |
| [wquguru/dasheng](https://github.com/wquguru/dasheng) | 111 | 工具 | 英语朗读工具经 ZenMux 调用 Jev，判断转写词语是否匹配及错误类别；不评价声学发音。 |
| [0xNatoshi/jev-codex-router](https://github.com/0xNatoshi/jev-codex-router) | 173 | 工具 | 本地路由服务使用 Jev 为 Codex 模型调用选择模型档位和思考深度，依赖上游路由运行时。 |
| [RomanSlack/jev-drone](https://github.com/RomanSlack/jev-drone) | 112 | 工具 | MuJoCo 无人机模拟器从相机提取结构化场景，使用 Jev 辅助飞行状态判断，再由代码控制动作。 |
| [FBddcz/embodied-jev](https://github.com/FBddcz/embodied-jev) | 163 | 工具 | MuJoCo 机器人工作台提供 TypeSafe Jev 决策后端，向 Jev 发送结构化文本状态。 |
| [kevinbadi/hyperedit](https://github.com/kevinbadi/hyperedit) | 171 | 工具 | 视频编辑项目接入 Jev 选择编辑工作流和媒体候选，具体调用位于服务端脚本。 |
| [FerryCorleone/crush-monitor](https://github.com/FerryCorleone/crush-monitor) | 114 | 工具 | 聊天文本分析工具使用 TypeSafe SDK 批量请求 Jev 的情绪、意图和回复评价。 |
| [vinilana/jev-eval-agent](https://github.com/vinilana/jev-eval-agent) | 103 | 工具 | 比较直接工具选择与 Jev 预先选择工具的智能体评价项目，Jev 通过 SDK 发出真实请求。 |
| [tinyhumansai/opencompany](https://github.com/tinyhumansai/opencompany) | 196 | 工具 | 多智能体运行时通过 TinyHumans 的 System One 代理请求 Jev，选择发言和任务转交目标。 |
| [kitfunso/hippo-memory](https://github.com/kitfunso/hippo-memory) | 752 | 工具 | 智能体记忆工具提供默认关闭的 Jev 检索重排器，启用时发送候选文本给 TypeSafe。 |
| [timpratim/macbrow](https://github.com/timpratim/macbrow) | 113 | 工具 | 语音 Mac 与浏览器控制工具使用 Jev 选择工具和参数，并可转交 jev-ultrafast 执行浏览器步骤。 |
| [comet-ml/opik](https://github.com/comet-ml/opik) | 22,183 | 工具 | 可观测性平台包含 TypeSafe Python SDK 插桩，追踪同步与异步 System One 调用。 |
| [CatCatUncle/openworkbuddy](https://github.com/CatCatUncle/openworkbuddy) | 173 | 工具 | 本地办公助手通过 TypeSafe 或 OpenRouter 请求 Jev，提供判断接口和目标验收功能。 |
| [mohsen1/llm-debugger-vscode-extension](https://github.com/mohsen1/llm-debugger-vscode-extension) | 359 | 工具 | VS Code 调试扩展通过 Jev 判断下一步调试动作，生成模型承担代码生成等工作。 |
| [Dicklesworthstone/skillranker](https://github.com/Dicklesworthstone/skillranker) | 108 | 工具 | Rust CLI 使用实时会话上下文请求 Jev，为下一步选择和排序技能。 |
| [anton-abyzov/specweave](https://github.com/anton-abyzov/specweave) | 163 | 工具 | 开发工作流工具内置 Jev HTTP 客户端与命令，支持有界类型化判断和浏览器候选选择。 |
| [truespar/sentio](https://github.com/truespar/sentio) | 246 | 工具 | 邮件平台提供可选 TypeSafe Jev 分类后端，对邮件作结构化标签判断。 |
| [morganlinton/Albatross](https://github.com/morganlinton/Albatross) | 230 | 工具 | 终端编程智能体提供默认关闭的 Jev 判断模式，可先观察判断结果再启用受限直接回答。 |
| [kunpengtalk/OmniStudio](https://github.com/kunpengtalk/OmniStudio) | 144 | 工具 | 模型工作台提供本地与云端 System One 后端，可用自有凭据连接 TypeSafe；本地模型不等于 Jev。 |
| [LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j) | 429 | 工具 | Java SDK 接入 TypeSafe System One，提供类型化问题、判断路由与护栏接口。 |
| [oficcejo/aiagents-stock](https://github.com/oficcejo/aiagents-stock) | 1,942 | 工具 | 股票研究工具可选调用 Jev 返回评级和新闻情绪等结构化结果；本市场未接账户或执行交易。 |
| [OneWave-AI/claude-skills](https://github.com/OneWave-AI/claude-skills) | 301 | 集合/目录 | Skill 集合包含 Jev 接入、审查与评价工作流，以及真实调用 Jev 的标准和阈值扫描脚本。 |
| [JamesANZ/medical-mcp](https://github.com/JamesANZ/medical-mcp) | 113 | 工具 | 医学文献 MCP 服务提供可选 Jev 检索重排，对问题与文献摘要的匹配程度作判断。 |

例如 `npm run jev -- show docjev`、`npm run jev -- show macbrow` 返回固定提交、证据和上游用法。
本轮工具及集合均返回 `install: null`；它们需要各自独立的运行环境。

## 每日发现：2026-09-21（main）

本轮检查 109 个去重候选，新增 **71 个独立外部项目**。Star 为检查时的 GitHub API 快照，
按 GitHub `updated_at` 倒序排列；最近推送时间、许可证、提交和证据均保存在机器目录。
**以下项目只完成来源核实，未安装或运行。** `list` / `show` 可查询；暂不加入模型路由候选。
这些新增项位于 `main`，不包含在现有 `v0.1.2` 安装快照中。

[本轮审核记录](docs/discovery/2026-09-21.md) · [使用说明](plugins/jev-assistant/skills/jev-assistant/references/external-projects.md)

| 项目 | Star | 类型 | 已核实的 Jev 用途 |
| --- | ---: | --- | --- |
| [Sac-Y/Jev-cu](https://github.com/Sac-Y/Jev-cu) | 469 | 工具 | Jev 从界面文字候选中选择操作，宿主 Computer Use 执行；Skill 依赖仓库根目录脚本。 |
| [itsmostafa/typesafe-mcp](https://github.com/itsmostafa/typesafe-mcp) | 134 | 工具 | Go MCP 工具将 TypeSafe Jev 的概率判断提供给智能体宿主。 |
| [browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast) | 11,789 | 工具 | Jev 选择浏览器操作与目标元素，文本填写交给独立语言模型。 |
| [jarrodwatts/jev-trader](https://github.com/jarrodwatts/jev-trader) | 1,526 | 工具 | 可选 Jev 订单簿决策适配器；默认模型为 mock，市场未启用交易或复现收益。 |
| [jaredpalmer/kev](https://github.com/jaredpalmer/kev) | 1,011 | 工具 | 自托管模型仓库包含调用 Jev 的比较评价客户端；不将本地主模型标为 Jev。 |
| [wuyoscar/jev-skill](https://github.com/wuyoscar/jev-skill) | 148 | 集合/目录 | 九个 Jev 工作流 Skill 与调用脚本集合，包含通过 OpenRouter 请求 Jev 的封装。 |
| [rmalde/minecraft-agent](https://github.com/rmalde/minecraft-agent) | 283 | 工具 | 规划模型给出目标，Jev 从 Minecraft 当前状态选择可执行动作。 |
| [tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) | 5,147 | 工具 | Claude Code 插件使用 Jev 判断应保留的工具调用和结果，处理会话上下文。 |
| [Anil-matcha/awesome-jev-by-typesafe](https://github.com/Anil-matcha/awesome-jev-by-typesafe) | 705 | 集合/目录 | Jev 用例和开发示例目录，包含实际调用 TypeSafe SDK 的 Python 入门代码。 |
| [superagents-lab/jev-search](https://github.com/superagents-lab/jev-search) | 299 | 工具 | Jev 选择搜索来源与查询参数，并对 Search1API 返回的结果评分。 |
| [bespokelabsai/nimble](https://github.com/bespokelabsai/nimble) | 1,092 | 工具 | 本地模型研究仓库包含使用 TypeSafe Jev API 评价公共基准的独立脚本。 |
| [uehaj/jev-semgrep](https://github.com/uehaj/jev-semgrep) | 117 | 工具 | 使用 Jev 按语义评价文本行，支持跨语言的意义搜索。 |
| [kerpopule/hermes-jev-skills](https://github.com/kerpopule/hermes-jev-skills) | 253 | 工具 | Hermes 的 Jev 插件与 Skill 集合，覆盖模型路由、上下文和浏览器操作；需上游运行时。 |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | 450 | 工具 | 在智能体回合中使用 Jev 的类型化判断选择响应与工作流程。 |
| [lakeday-org/perch](https://github.com/lakeday-org/perch) | 165 | 工具 | 以 Jev 的结构化问题实现语义代码检查和自定义规则检查。 |
| [TianyuCodings/NanoJev](https://github.com/TianyuCodings/NanoJev) | 1,392 | 工具 | 本地主模型以外，仓库包含真实 Jev API 游戏比较脚本；仅收录其 Jev 评价能力。 |
| [tamaratran/jev-pruner](https://github.com/tamaratran/jev-pruner) | 128 | 工具 | Claude Code 插件在命令完成后使用 Jev 筛减 Bash 输出。 |
| [kyotofin/tax-doc-classifier](https://github.com/kyotofin/tax-doc-classifier) | 298 | 工具 | 将税务文档页面文本交给 Jev 判断表单类型与页面类别；未复现上游准确率声明。 |
| [realZachi/pg-jev](https://github.com/realZachi/pg-jev) | 248 | 工具 | PostgreSQL 扩展通过 Jev 对数据行进行语义筛选、分类和排序。 |
| [NiazMorshed2007/jev-review](https://github.com/NiazMorshed2007/jev-review) | 183 | 工具 | 本地 MCP 服务使用 Jev 对代码质量维度给出结构化评分。 |
| [jkudish/jev-mcp](https://github.com/jkudish/jev-mcp) | 158 | 工具 | 通过 MCP 向智能体提供 TypeSafe Jev 的类型化判断与概率结果。 |
| [thruwire/foreman](https://github.com/thruwire/foreman) | 438 | 工具 | 使用 Jev 观察开发任务状态，辅助识别阻塞与需要独立验证的工作。 |
| [JoasASantos/NeuroSploit](https://github.com/JoasASantos/NeuroSploit) | 1,370 | 工具 | 安全测试框架的可选 Jev 发现项复核层；本市场仅登记，不执行安全测试。 |
| [devagrawal09/jev-review](https://github.com/devagrawal09/jev-review) | 409 | 工具 | Jev 对 Git 差异或代码库进行有界审查，配有本地结果看板。 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 11,836 | 工具 | 交易平台包含可选 Jev 交易前判断层；本市场未连接账户或执行订单。 |
| [ekzhang/openjev-sglang](https://github.com/ekzhang/openjev-sglang) | 223 | 工具 | 自托管模型仓库的 BoolQ 脚本支持通过 OpenRouter 调用真实 Jev 做比较评价。 |
| [logan-markewich/jeff](https://github.com/logan-markewich/jeff) | 168 | 工具 | 自托管模型仓库包含面向 TypeSafe 官方端点的 JevBench 比较入口。 |
| [droidrun/mobile-jev](https://github.com/droidrun/mobile-jev) | 275 | 工具 | Jev 选择 Android 操作，由 Mobilerun API 执行，提供工作室和 CLI。 |
| [BillionsBobby/JevRouter](https://github.com/BillionsBobby/JevRouter) | 114 | 工具 | Jev 从模型、工具和智能体候选中选择目标，上游代码处理可用性与执行约束。 |
| [kitze/skillbox](https://github.com/kitze/skillbox) | 215 | 工具 | 自托管技能库的可选 Jev 推荐，通过用户配置的 TypeSafe 或网关提供商调用。 |
| [notque/vexjoy-agent](https://github.com/notque/vexjoy-agent) | 421 | 工具 | 以 Jev 分类请求并选择智能体、Skill 或流水线的可选路由。 |
| [sutro-sh/jev-align](https://github.com/sutro-sh/jev-align) | 237 | 工具 | 围绕 Jev 与人类反馈构建和校准 AI 判断函数的实验性 CLI。 |
| [brainstormity/Jev-X-Sentiment-Analysis](https://github.com/brainstormity/Jev-X-Sentiment-Analysis) | 133 | 工具 | 加密市场舆情应用的 TypeSafe Jev 评价层；未接入个人数据或执行分析任务。 |
| [typesafe-ai/typesafe-sdk-python](https://github.com/typesafe-ai/typesafe-sdk-python) | 149 | 工具 | TypeSafe 维护的 Python SDK，提供 System One 类型化请求客户端。 |
| [standardagents/jevpilot](https://github.com/standardagents/jevpilot) | 122 | 工具 | 驾驶模拟器向 Jev 提交道路状态和候选路径，由本地代码完成控制计算。 |
| [moritzkremb/jev-voice-browser](https://github.com/moritzkremb/jev-voice-browser) | 164 | 工具 | 语音浏览器应用使用服务端 Jev 判断转写文本的意图、目标和完成状态。 |
| [kunchenguid/compact-adviser](https://github.com/kunchenguid/compact-adviser) | 149 | 工具 | 使用 Jev 判断会话是否到达适合压缩的工作边界。 |
| [fhshaik/typesafe-mario](https://github.com/fhshaik/typesafe-mario) | 298 | 工具 | 实验性模拟器控制器使用 Jev 从合法手柄动作中选择下一步。 |
| [dabit3/jev-experiments](https://github.com/dabit3/jev-experiments) | 339 | 集合/目录 | 多个独立 Jev 应用示例，已查看其中客服辅助示例的 SDK 调用。 |
| [jkudish/jev-browser](https://github.com/jkudish/jev-browser) | 180 | 工具 | Jev 从网页控件选择动作，浏览器循环提供 CLI、MCP 和库接口。 |
| [AgentiLoop/Agent](https://github.com/AgentiLoop/Agent) | 617 | 工具 | Mac 智能体在已有硬规则后，可选调用 Jev 评价 shell 命令的数据破坏风险。 |
| [nicobailon/pi-interactive-shell](https://github.com/nicobailon/pi-interactive-shell) | 587 | 工具 | Pi 交互终端的可选 Jev 语义监控，需显式开启并配置提供商凭据。 |
| [gargpratyush/jev-router](https://github.com/gargpratyush/jev-router) | 255 | 工具 | Jev 为 Claude Code 或 Codex 的新用户回合选择模型。 |
| [y0usaf/pi-jev](https://github.com/y0usaf/pi-jev) | 122 | 工具 | Pi 扩展提供 Jev 工具调用判断、命令输出判断和类型化问答工具。 |
| [DevMortimer/pi-warden](https://github.com/DevMortimer/pi-warden) | 106 | 工具 | Pi 扩展通过 Jev 检查写入内容与项目规则的符合程度。 |
| [yonatangross/orchestkit](https://github.com/yonatangross/orchestkit) | 278 | 工具 | 工具包包含可选 Jev 会话类别判断，可使用观察模式。 |
| [harness/mcp-server](https://github.com/harness/mcp-server) | 102 | 工具 | Harness MCP 可选调用 TypeSafe 对流水线失败类别提供辅助判断。 |
| [vercel-labs/ai-cli](https://github.com/vercel-labs/ai-cli) | 808 | 工具 | 终端工具提供结构化评价，README 指定 Jev 为默认评价模型。 |
| [devagrawal09/stanley-code](https://github.com/devagrawal09/stanley-code) | 101 | 工具 | Jev 为代码工作流选择路径，并对受限证据作类型化判断。 |
| [narumiruna/pi-extensions](https://github.com/narumiruna/pi-extensions) | 586 | 工具 | Pi 扩展集合提供 Jev 类型化判断、上下文筛选和语义检索。 |
| [coldteadotai/abide](https://github.com/coldteadotai/abide) | 196 | 工具 | 向 Jev 提交项目规则和代码差异，辅助检查规则违反情况。 |
| [kitze/unclutter](https://github.com/kitze/unclutter) | 146 | 工具 | 浏览器扩展使用 Jev 判断页面杂乱元素，并保存可复用规则。 |
| [DecapodLabs/decapod](https://github.com/DecapodLabs/decapod) | 233 | 工具 | 项目治理工具在 assurance.evaluate 中可选请求 Jev 的结构化判断。 |
| [typesafe-ai/typesafe-sdk-js](https://github.com/typesafe-ai/typesafe-sdk-js) | 182 | 工具 | TypeSafe 维护的 JavaScript 和 TypeScript SDK，提供 System One 请求客户端。 |
| [fatwang2/awesome-jev](https://github.com/fatwang2/awesome-jev) | 178 | 集合/目录 | Jev 项目目录在 GitHub 工作流中接入 Jev Review Action 处理提交审查。 |
| [WrongStack/WrongStack](https://github.com/WrongStack/WrongStack) | 329 | 工具 | 编程智能体提供可配置的 Jev 类型化决策工具与可选判断功能。 |
| [juspay/neurolink](https://github.com/juspay/neurolink) | 134 | 工具 | 多提供商 SDK 提供 TypeSafe Jev decide 接口及可选路由与上下文判断。 |
| [dbreunig/building-with-jev-skill](https://github.com/dbreunig/building-with-jev-skill) | 126 | Skill | 可安装的 Jev 编程指引 Skill，覆盖问题设计、状态和结果组合；不提供独立执行器。 |
| [marvikomo/code-lens-ai](https://github.com/marvikomo/code-lens-ai) | 182 | 工具 | 代码分析工具可选使用 TypeSafe Jev 为文件标注架构层。 |
| [nicobailon/pi-mcp-adapter](https://github.com/nicobailon/pi-mcp-adapter) | 1,500 | 工具 | Pi MCP 适配器可选使用 Jev 进行语义搜索和脚本评价。 |
| [rokbenko/quackd](https://github.com/rokbenko/quackd) | 219 | 工具 | 机器人 CLI 的可选 Jev 离散步骤选择器；上游声明尚未完成真实 API 或硬件验证。 |
| [monotykamary/pi-fabric](https://github.com/monotykamary/pi-fabric) | 241 | 工具 | Pi 工具运行时提供 Jev 类型化判断、有界循环和可选浏览器连接。 |
| [liuyanghejerry/Clausura](https://github.com/liuyanghejerry/Clausura) | 203 | 工具 | CI 工具可选使用 Jev 复核发现项，再由确定性规则决定流水线结果。 |
| [MillionSend/millionsend](https://github.com/MillionSend/millionsend) | 166 | 工具 | 邮件平台包含可选异步 Jev 内容评价；本市场未连接邮箱或发送消息。 |
| [delexw/claude-code-trace](https://github.com/delexw/claude-code-trace) | 370 | 工具 | 会话日志查看器可选使用 Jev 评价智能体进展、工具使用和效率。 |
| [calebl/ynab-mcp-server](https://github.com/calebl/ynab-mcp-server) | 141 | 工具 | 预算 MCP 服务可选使用 Jev 提议交易分类；本市场未读取账户或交易记录。 |
| [caliber-ai-org/ai-setup](https://github.com/caliber-ai-org/ai-setup) | 1,276 | 工具 | 开发配置同步工具可选使用 Jev 筛选过期工具上下文。 |
| [Arize-ai/openinference](https://github.com/Arize-ai/openinference) | 1,225 | 工具 | 包含 Python 和 JavaScript TypeSafe SDK 的追踪插桩与调用示例。 |
| [ielab/llm-rankers](https://github.com/ielab/llm-rankers) | 211 | 工具 | 检索研究仓库包含使用 Jev 进行多种文档重排序的实验。 |
| [donvito/ai-backends](https://github.com/donvito/ai-backends) | 146 | 工具 | API 服务通过评价端点提供 TypeSafe Jev Choice、Score 和 Noul 判断。 |
| [cequence-io/openai-scala-client](https://github.com/cequence-io/openai-scala-client) | 248 | 工具 | Scala 多提供商客户端包含 TypeSafe System One 服务接口。 |

在 main 检出目录中运行 `npm run jev -- show jev-voice-browser` 可查看来源和用法。
工具、SDK 和集合返回 `install: null`；安装步骤以固定提交的 `usageUrl` 为准。

## QuantSkills 接入

已登记 [QuantSkills](https://github.com/quantskills/quantskills)，Jev 可将“寻找因子挖掘、IC 评价、回测等量化工具”的请求路由到该目录。
这是**本市场提供的 Jev 路由接入**；尚无证据表明上游目录原生支持 Jev。目录本身没有 `SKILL.md`，
`show quantskills` 会返回来源与 `install: null`，具体项目需按各自许可证、依赖和接口安装。
本次按用户指定收录，未复制上游源码。见 [接入与使用边界](plugins/jev-assistant/skills/jev-assistant/references/quantskills.md)。

后续自动发现按 [每日收录规则](docs/DAILY-DISCOVERY.md)执行；收录不代表项目已通过完整功能测试。

## 运行助手工具

```sh
git clone https://github.com/kangshifu1/jev-skills-market.git
cd jev-skills-market
git checkout v0.1.2
npm ci
npm run jev -- list
npm run jev -- show jev-computer-use
npm run jev -- show quantskills
npm run jev -- route "寻找 QuantSkills 的因子挖掘和 IC 评价工具"
npm run jev -- route "帮我测试浏览器里的报表筛选功能"
npm run demo
```

默认路由只展示将提交给 Jev 的请求，不消耗 API、不伪造推荐结果。
在本地环境安全配置 `TYPESAFE_API_KEY` 后，添加 `--live` 可实际调用 TypeSafe。
路由返回推荐、无匹配或需复核，**不会自动执行推荐技能**。阈值是待评估的启发式参数。

## 语音聊天如何接入

```mermaid
flowchart LR
    Voice[语音 / 文字] --> STT[转写 / 对话模型]
    STT --> Jev[Jev 选择有界动作]
    Jev --> Host[宿主授权与会话检查]
    Host --> Browser[独立 Computer Use]
    Browser --> Evidence[核验结果]
    Evidence --> Reply[对话回复 / TTS]
```

Jev 负责选择动作；对话模型负责连续聊天；STT/TTS 负责音频。
已提供打断、过期结果丢弃、一次性执行和具体动作确认的状态机。实际麦克风、对话模型、
STT/TTS 接口和聊天 UI 尚待接入。见 [语音架构](plugins/jev-assistant/skills/jev-voice-assistant/references/architecture.md)。

金融方向首版聚焦数据与研究，不提供实盘下单。指标工具假定净值已扣除成本且没有外部现金流，
不是完整回测引擎；示例数据为合成数据。

## 贡献与验证

```sh
npm test
npm run validate
# 可选：设置 TYPESAFE_API_KEY 后进行真实 API 测试
npm run test:live
```

注册新技能的流程见 [CONTRIBUTING.md](CONTRIBUTING.md)。独立技能应保留自己的仓库、许可证与
发布版本，市场登记其可核查的能力和依赖。来源校验见 [upstream.lock.json](upstream.lock.json)。
设计记录见 [设计文档](docs/plans/2026-09-19-design.md)，发布说明见 [CHANGELOG.md](CHANGELOG.md)。

v0.1.2 真实 Jev 路由冒烟测试 **6/6 通过**，包括 QuantSkills 中英文发现、金融指标和普通聊天无匹配。见 [本次脱敏记录](docs/quantskills-routing-2026-09-19.json)。八项本地测试与安装后的助手 CLI 检查通过；不代表上游量化工具已执行或完成质量评测。
