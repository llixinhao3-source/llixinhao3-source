![Enterprise AI](https://raw.githubusercontent.com/llixinhao3-source/llixinhao3-source/main/cover.svg)

# 企业 AI 应用开发 · Applied AI Engineering

我关注 AI 如何参与企业运营，尤其是商品内容生产、知识检索和业务审批。这里的六个独立原型都能在浏览器里试用。下载仓库，解压后打开 `index.html` 即可。

**想先看一个？** 试试商品讲解台的 B02。两条商品记录的容量不一致，主播应该说什么？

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
