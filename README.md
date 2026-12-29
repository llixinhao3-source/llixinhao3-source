![Enterprise AI](https://raw.githubusercontent.com/llixinhao3-source/llixinhao3-source/main/cover.svg)

# 企业 AI 应用开发 · Applied AI Engineering

我从电商运营场景出发，研究如何让 AI 完成可审核的任务。业务人员定义目标和验收规则，工程实现负责执行、留痕和失败恢复。

## 主项目 · 新品上架审核台

[![五款模拟商品的审核结果](https://raw.githubusercontent.com/llixinhao3-source/enterprise-ai-agent/main/launch/scorecard.svg)](https://github.com/llixinhao3-source/enterprise-ai-agent)

**如果商品资料互相矛盾，AI 还应该生成标题吗？** 我把五款模拟商品接入检索、图像校正和审批流程。试试 OR-102，看看系统为什么在调用图片模型前就停下。

[项目与运行说明](https://github.com/llixinhao3-source/enterprise-ai-agent) · [交互回放，另存为 HTML](https://raw.githubusercontent.com/llixinhao3-source/enterprise-ai-agent/main/launch/demo.html) · [逐件记录](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/launch/replay.json) · [并发与权限测试](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/launch/checks.py)

## 三个可复现的工程案例

| 业务问题 | 工程实现 | 验证证据 |
| --- | --- | --- |
| [报修与运营纪要能共用一套审批吗？](https://github.com/llixinhao3-source/enterprise-ai-agent) | 配置分离 · MCP · 独立进程 · FastAPI | [跨入口审批和重复提交测试](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/test_handoff.py) |
| [相似的资料能直接作为答案吗？](https://github.com/llixinhao3-source/enterprise-rag-eval) | BGE · SQLite 向量检索 · BM25 · 拒答策略 | [新题实测，含误拒样例](https://github.com/llixinhao3-source/enterprise-rag-eval/blob/main/holdout-results.json) |
| [校正偏色后，商品边缘是否改善？](https://github.com/llixinhao3-source/jewelry-ai-retouch) | 微型条件扩散 · LoRA · ComfyUI | [合成图训练对照](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/diffusion-results.json) · [服务验证](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/service-results.json) |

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
