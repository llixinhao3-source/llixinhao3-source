![Enterprise AI](https://raw.githubusercontent.com/llixinhao3-source/llixinhao3-source/main/cover.svg)

# 企业 AI 应用开发 · Applied AI Engineering

我关注企业怎样把 AI 接入日常工作。业务团队定义要达成的目标、必须核对的依据和验收标准。工程团队把这些要求落实到工具调用、人工审批和可追溯的执行记录中。

## [主项目 · 通用企业 AI 任务执行框架](https://github.com/llixinhao3-source/enterprise-ai-agent)

换一个部门，哪些代码可以复用？我把业务规则和工具实现放在独立目录，让不同场景共用任务规划、复核、审批和执行记录。通过 REST 或 MCP 提交请求，审批后才执行已注册的动作。

[框架与快速启动](https://github.com/llixinhao3-source/enterprise-ai-agent) · [业务配置](https://github.com/llixinhao3-source/enterprise-ai-agent/tree/main/business) · [跨场景测试](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/test_scenarios.py)

## 三个可复现的工程案例

| 业务问题 | 工程实现 | 验证证据 |
| --- | --- | --- |
| [报修与运营纪要能共用一套审批吗？](https://github.com/llixinhao3-source/enterprise-ai-agent) | 配置分离 · MCP · 独立进程 · FastAPI | [跨入口审批和重复提交测试](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/test_handoff.py) |
| [相似的资料能直接作为答案吗？](https://github.com/llixinhao3-source/enterprise-rag-eval) | BGE · SQLite 向量检索 · BM25 · 拒答策略 | [新题实测，含误拒样例](https://github.com/llixinhao3-source/enterprise-rag-eval/blob/main/holdout-results.json) |
| [校正偏色后，商品边缘是否改善？](https://github.com/llixinhao3-source/jewelry-ai-retouch) | 微型条件扩散 · LoRA · ComfyUI | [合成图训练对照](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/diffusion-results.json) · [服务验证](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/service-results.json) |

[行业案例 · 商品上架](https://github.com/llixinhao3-source/enterprise-ai-agent/tree/main/launch) 展示检索、图像处理与版本审批如何协作。

以上项目使用公开或模拟数据，复现步骤见各仓库 README。实验结果只描述列出的测试条件。

## 六个浏览器体验版

下载仓库，解压后打开 `index.html` 体验基础交互。完整 Python 服务和训练需要单独运行。

| 项目 | 可以亲手验证的问题 | 核心实现 |
| --- | --- | --- |
| [工单审核台](https://github.com/llixinhao3-source/enterprise-ai-agent) | 同一个请求批准两次会怎样？ | 审批状态与去重 |
| [商品讲解台](https://github.com/llixinhao3-source/ai-live-commerce) | 规格冲突时，哪些内容还可以播？ | SKU 核验与语音 |
| [白底精修实验室](https://github.com/llixinhao3-source/jewelry-ai-retouch) | 如何避免把银色高光当成背景？ | 像素掩码与差异计数 |
| [文档问答与评测](https://github.com/llixinhao3-source/enterprise-rag-eval) | 找不到资料时，问答系统会拒答吗？ | BM25 与来源引用 |
| [商品短片工作台](https://github.com/llixinhao3-source/ai-video-studio) | 一张图怎样做成三镜头竖屏短片？ | Canvas 与 MediaRecorder |
| [记账应用生成器](https://github.com/llixinhao3-source/ai-software-builder) | 怎样让模型选择字段，又不执行模型生成的代码？ | 结构化字段与 HTML 模板 |

## 工程实践

- **工具调用**　让模型提出候选操作，保留规则验证和人工审批。
- **商品视觉**　用自制样本隔离变量，让画面变化可以复查。
- **知识检索**　把原始出处和失败样例放在答案旁边。

Public demos use synthetic examples or public references. Each includes Node.js tests. Optional local inference is available for routing, document QA and app generation.

[早期电商自动化探索](https://github.com/llixinhao3-source/-ecommerce-agent) · [AI 桌面交互](https://github.com/llixinhao3-source/claw-ga)
