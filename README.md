<h1 align="center">WXY</h1>

<p align="center">
  <b>AI / Agent 工程方向 </b>
</p>

<p align="center">
  把 RAG、Agent 记忆、轨迹诊断与推理调度，做成可复现、可量化的开源工具
</p>

<p align="center">
  <img src="https://img.shields.io/badge/open--source-4%20projects-brightgreen?style=flat-square" alt="4 open-source projects">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/focus-AI%20%2F%20Agent-blue?style=flat-square" alt="AI and Agent">
</p>

---

## 我在做什么

我关注 AI / Agent 工程里那些「知道结果不对，却说不清哪里不对」的问题：

- RAG 召回了错误内容，怎么定位是切分、召回还是重排？
- Agent 记忆越积越多，怎么让过期信息自然淡出？
- Agent 失败了，怎么区分根因与后续症状？
- 推理服务为什么排队，怎样量化调度策略对吞吐、尾延迟和成本的影响？

我的做法是：**先写评测框架，再写被测系统；固定其他变量，只让一个因素变化。**

## 开源项目

| 项目 | 解决的问题 | 可复现结果（自建语料 / 仿真 / 真实模型复核） | 入口 |
|---|---|---|---|
| **DocLens** | RAG 检索质量体检：分阶段评测、分段归因、消融调优 | 52 条标注用例；特征重排 NDCG@10 0.897，真实 LLM 重排 0.934（3 次重复） | [代码](https://github.com/WXY-294/doclens) · [报告](https://wxy-294.github.io/doclens/) |
| **MemoryLayer** | Agent 记忆遗忘、冲突检测与演化链回溯 | 陈旧回答率 0.433 → 0.000；12 条旧记忆降级留存 | [代码](https://github.com/WXY-294/memorylayer) · [报告](https://wxy-294.github.io/memorylayer/) |
| **AgentTrace** | Agent 轨迹根因归因与工具描述质量评测 | 模拟器 + 真实模型两套结果：缺参数契约两边都 0%；真实模型下 B/C 完成率 97%/100%，一次通过样本中冗长描述约多 14% token，而非显著降低成功率 | [代码](https://github.com/WXY-294/agenttrace) · [模拟器报告](https://wxy-294.github.io/agenttrace/) |
| **ServeBench** | 推理服务调度、尾延迟与成本压测 | 确定性仿真中，连续批相对静态批吞吐 +60.0%、E2E P99 −46.7%、成本 −35.9% | [代码](https://github.com/WXY-294/servebench) · [报告](https://wxy-294.github.io/servebench/) |

> 四个项目均采用 MIT 许可证。多数评测数字来自各自自建语料或确定性仿真；AgentTrace 与 DocLens 另外报告了标注模型名的真实 API 调用结果。这些数字用于方案相对比较，不代表真实生产环境性能。

## 我坚持的工程原则

1. **指标先可信** —— 评测框架必须能检出已知错误，再用它评价系统。
2. **对照只变一个变量** —— 负载、硬件、配置和随机种子固定，结论才能归因。
3. **结果必须可复现** —— 仓库自带语料、评测集、自测和在线报告。
4. **边界要写清楚** —— 明确哪些结论成立、哪些场景不适用。
5. **模拟与真实分开报告** —— 规则模拟器负责离线复现与假设生成；真实模型结果必须单独列出，不能用前者替代后者。

## 技术关键词

`AI Agent` · `RAG` · `LLM Evaluation` · `Agent Memory` · `Tool Use` · `Failure Attribution` · `Real-LLM A/B` · `Inference Scheduling` · `Java` · `Python` · `CLI` · `GitHub Actions`

---

<p align="center">
  正在寻找 AI / Agent 实习机会。
</p>

<p align="center">
  邮箱：<a href="mailto:2949719173@qq.com">2949719173@qq.com</a> · GitHub：<a href="https://github.com/WXY-294">@WXY-294</a>
</p>
