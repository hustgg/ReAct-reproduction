  ---
  # ReAct-reproduction

  复现论文 ReAct 中 HotpotQA 部分的实验。

  ## 实验说明

  模型

  使用 Groq 免费 API 替代原论文的 OpenAI API，分别测试了两个模型：

  - llama-3.1-8b-instant
  - llama-3.1-70b-versatile

  修改说明

  - 将原实验的 500 次循环缩减为 10 次（受限于免费 API 调用频率及网络波动）
  - 修复原仓库 hotpotqa.ipynb 中缺少 import requests 的问题

  ## 实验结果与分析

  两个模型的表现均不理想，符合论文中小模型在 ReAct 框架下表现较差的结论：

  - 8b 模型：第一步即陷入错误循环，无法正常推理
  - 70b 模型：能多推理几步，但最终仍陷入错误循环

  70b 模型整体优于 8b 模型，但受限于模型能力，二者均无法稳定完成 ReAct 的
  Thought→Action→Observation 循环。

  ## 核心理解

  ReAct 的核心思路是将 CoT（链式推理）与 Action（工具调用）相结合：模型不仅思考，还能主
  动搜索外部信息，从而提升复杂问答任务的表现。

  ---
