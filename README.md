![Enterprise AI](https://raw.githubusercontent.com/llixinhao3-source/llixinhao3-source/main/cover.svg)

# 企业 AI 应用开发 · Applied AI Engineering

我做企业 AI 应用开发，重点是任务执行、知识检索和视觉质量评测。设计系统时，我先明确业务上哪些操作需要审批、哪些答案必须有出处、什么情况下应该保留原图，再把这些要求写成可运行的测试。

## [主项目 · 通用企业 AI 任务执行框架](https://github.com/llixinhao3-source/enterprise-ai-agent)

设备报修、运营复盘、培训归档和运输异常共用一套审批流程。培训归档只需新增配置就能复用笔记工具。运输异常需要单独存储，我为它增加了[独立插件](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/business/logistics.py)。两种接入方式都沿用原有的审批和审计逻辑。

[框架与快速启动](https://github.com/llixinhao3-source/enterprise-ai-agent) · [业务配置](https://github.com/llixinhao3-source/enterprise-ai-agent/tree/main/business) · [跨场景测试](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/test_scenarios.py)

## 三个可复现的工程案例

| 业务问题 | 工程实现 | 验证证据 |
| --- | --- | --- |
| [从 MCP 提交的任务能在 REST 审批吗？](https://github.com/llixinhao3-source/enterprise-ai-agent) | 配置分离 · MCP · 独立进程 · FastAPI | [跨入口审批和重复提交测试](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/test_handoff.py) |
| [同一问题换部门或日期，应该引用哪份制度？](https://github.com/llixinhao3-source/enterprise-rag-eval) | BGE · SQLite 向量检索 · BM25 · 拒答策略 | [8 个模拟问题，BGE 从 3 题正确提高到 7 题](https://github.com/llixinhao3-source/enterprise-rag-eval/blob/main/scoped-results.json) |
| [换到文档、零件和色卡，校正还有效吗？](https://github.com/llixinhao3-source/jewelry-ai-retouch) | 微型条件扩散 · LoRA · ComfyUI | [三组误差均上升，保留失败结果](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/transfer-results.json) · [服务验证](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/service-results.json) |

[行业案例 · 商品上架](https://github.com/llixinhao3-source/enterprise-ai-agent/tree/main/launch) 展示检索、图像处理与版本审批如何协作。

以上项目使用公开或模拟数据，复现步骤见各仓库 README。实验结果只描述列出的测试条件。

## 六个浏览器体验版

下载仓库，解压后打开 `index.html` 体验基础交互。完整 Python 服务和训练需要单独运行。

| 项目 | 可以亲手验证的问题 | 核心实现 |
| --- | --- | --- |
| [工单审核台](https://github.com/llixinhao3-source/enterprise-ai-agent) | 同一个请求批准两次会怎样？ | 审批状态与去重 |
| [多场景语音讲解台](https://github.com/llixinhao3-source/ai-live-commerce) | 时间或地点有冲突，讲解会跳过吗？ | 字段核验与语音 |
| [白底精修实验室](https://github.com/llixinhao3-source/jewelry-ai-retouch) | 如何避免把银色高光当成背景？ | 像素掩码与差异计数 |
| [文档问答与评测](https://github.com/llixinhao3-source/enterprise-rag-eval) | 找不到资料时，问答系统会拒答吗？ | BM25 与来源引用 |
| [短片工作台](https://github.com/llixinhao3-source/ai-video-studio) | 培训和展览模板的分镜时长如何变化？ | Canvas 与 MediaRecorder |
| [业务表单生成器](https://github.com/llixinhao3-source/ai-software-builder) | 账本能记小数，签到能填半个人吗？ | 结构化字段与 HTML 模板 |

## 工程实践

- **工具调用**　让模型提出候选操作，保留规则验证和人工审批。
- **视觉评测**　用自制样本隔离变量，让画面变化可以复查。
- **知识检索**　把原始出处和失败样例放在答案旁边。

Public demos use synthetic examples or public references. Each includes Node.js tests. Optional local inference is available for routing, document QA and app generation.

[早期电商自动化探索](https://github.com/llixinhao3-source/-ecommerce-agent) · [AI 桌面交互](https://github.com/llixinhao3-source/claw-ga)
