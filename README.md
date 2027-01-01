![Enterprise AI Engineer · Applications, Multimodal AI, Solutions](https://raw.githubusercontent.com/llixinhao3-source/llixinhao3-source/main/cover.svg)

# 企业级 AI 应用工程师

我开发企业工作流、知识检索和多模态应用。做产品时，我会先和业务人员明确三件事——**AI 可以做什么、依据从哪里来、什么时候必须交给人。**

我把这些判断写进业务配置和验收测试，让不同部门能复用同一套执行代码。

| 方向 | 从这里开始 |
| --- | --- |
| **AI 应用开发** | [企业 Agent](https://github.com/llixinhao3-source/enterprise-ai-agent) · [RAG 知识检索](https://github.com/llixinhao3-source/enterprise-rag-eval) |
| **多模态与 AIGC** | [视觉模型训练与评测](https://github.com/llixinhao3-source/jewelry-ai-retouch) · [视频工作台](https://github.com/llixinhao3-source/ai-video-studio) · [语音讲解台](https://github.com/llixinhao3-source/ai-live-commerce) |
| **产品与解决方案** | [业务流程设计案例](https://github.com/llixinhao3-source/llixinhao3-source/blob/main/CASE-STUDY.md) · [业务应用生成器](https://github.com/llixinhao3-source/ai-software-builder) |

## 代表项目 · 同一张挂钟图，换个行业怎么用？

在课堂上，它用来教学生认时间。在仓库里，它提醒员工交班前核对时间。两者共用检索、图片质检和视频生成代码。项目配置决定引用哪份手册、哪些需求不能处理、什么时候需要主管复核。

[体验零售流程回放](https://htmlpreview.github.io/?https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/public-demo/studio.html) · [看仓储送审界面](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/experiments/preview11/review.png) · [本机运行与行业配置](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/PROJECT.md) · [English](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/README.en.md)

我还测试了渲染完成后进程突然退出会怎样。一次本机实验中，12 个排队任务和 1 个中断任务各留下 1 条交付记录。中断任务重做了渲染，约 150 秒后恢复。[查看实验数据](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/experiments/preview11/recovery.json)

## 01　应用开发 · Agent 与知识检索

**同一张审批单，两个员工同时点了批准，会执行几次？**  
我把工具调用、审批和执行记录放进一套可复用的工作流。报修、培训和物流各自配置规则。在并发测试中，一个请求成功，另一个收到 409，业务记录只写一次。

[FastAPI 与 MCP 协作](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/test_handoff.py) · [并发审批与回滚测试](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/test_workflows.py) · [PostgreSQL 队列压测](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/queue-postgres.json)

**同一句“培训申请交给谁”，换个部门或日期，答案会变。**  
我用 BGE、BM25 和 SQLite 向量检索做了对照。先限定部门与制度有效期，8 个模拟问题中，选对出处或正确拒答的数量从 3 个提高到 7 个。剩下那题问费用上限，系统却返回了一份只讲申请流程的文件。

[逐题对照](https://github.com/llixinhao3-source/enterprise-rag-eval/blob/main/scoped-results.json) · [检索与重排序代码](https://github.com/llixinhao3-source/enterprise-rag-eval/blob/main/rag.py)

## 02　多模态 AI · 图像、视频与语音

**图像校正模型什么时候应该停用？**  
我用 PyTorch 训练微型条件扩散模型，再用 LoRA 做颜色校正。3 张独立合成测试图上，平均绝对误差从底模的 0.06187 降到 0.01365。换成文档、零件和色卡，三组平均误差都比原图高。对这些场景，我会保留原图。

[训练代码](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/diffusion.py) · [训练对照](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/diffusion-results.json) · [迁移失败样例](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/transfer-results.json) · [ComfyUI 工作流](https://github.com/llixinhao3-source/jewelry-ai-retouch/blob/main/diffusion-workflow.json)

两个浏览器原型可以直接动手试。下载 ZIP，解压后打开 `index.html`。

- **[短片工作台](https://github.com/llixinhao3-source/ai-video-studio)**　把员工培训模板换成展览预告，观察分镜数量和时长如何变化。使用 Canvas 和 MediaRecorder 合成静音短片。 [下载体验](https://github.com/llixinhao3-source/ai-video-studio/archive/refs/heads/main.zip)
- **[语音讲解台](https://github.com/llixinhao3-source/ai-live-commerce)**　选择培训样例 T02。两个来源的时间有冲突，审核区保留原值，浏览器语音只播报确认过的信息。 [下载体验](https://github.com/llixinhao3-source/ai-live-commerce/archive/refs/heads/main.zip)

## 03　产品与解决方案 · 从需求到验收

**把哪一步放在前面，能避免一次无效的模型调用？**  
我用 5 款模拟商品比较两种审核顺序。先检查标题，再处理图像，扩散模型调用从 2 次降到 1 次。两种流程都是 1 款待审、4 款暂停。这个实验验证了调整顺序的价值，实际节省金额还需要生产数据。

[阅读方案与验收标准](https://github.com/llixinhao3-source/llixinhao3-source/blob/main/CASE-STUDY.md) · [交互演示与复现步骤](https://github.com/llixinhao3-source/enterprise-ai-agent/tree/main/launch) · [逐项执行记录](https://github.com/llixinhao3-source/enterprise-ai-agent/blob/main/launch/comparison.json)

**[业务应用生成器](https://github.com/llixinhao3-source/ai-software-builder)**　把一句需求变成可预览、可下载的 HTML 小应用。账本允许小数，库存允许负数，签到只接受正整数。网页使用关键词和模板，命令行可接本地模型选择字段。 [字段配置](https://github.com/llixinhao3-source/ai-software-builder/blob/main/business.js) · [下载体验](https://github.com/llixinhao3-source/ai-software-builder/archive/refs/heads/main.zip)

---

公开项目使用自制样本、模拟数据或公开资料。实验数字只适用于所列测试条件。

[早期电商自动化探索](https://github.com/llixinhao3-source/-ecommerce-agent) · [桌面交互探索](https://github.com/llixinhao3-source/claw-ga)
