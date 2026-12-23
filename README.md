<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0F2027,50:203A43,100:2C5364&text=WXY&fontColor=ffffff&fontSize=72&animation=fadeIn&fontAlignY=38&desc=AI%20%2F%20Agent%20Engineering&descAlignY=60&descSize=18" alt="WXY — AI / Agent Engineering" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&pause=1500&color=58A6FF&center=true&vCenter=true&width=700&lines=RAG+%C2%B7+Agent+Evaluation+%C2%B7+Memory+%C2%B7+Inference+Scheduling" alt="RAG · Agent Evaluation · Memory · Inference Scheduling" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-AI%20%2F%20Agent-4B6CB7?style=flat-square" alt="Focus: AI / Agent" />
  <img src="https://img.shields.io/badge/Open%20Source-4%20projects-2ea44f?style=flat-square" alt="4 open-source projects" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License" />
</p>

<p align="center">
  把 RAG、Agent 记忆、轨迹诊断与推理调度，做成<strong>可复现、可量化</strong>的开源工具。
</p>

---

## 🧭 我在做什么

我关注 AI / Agent 工程里那些「知道结果不对，却说不清哪里不对」的问题：

- RAG 召回了错误内容，怎么定位是切分、召回还是重排？
- Agent 记忆越积越多，怎么让过期信息自然淡出？
- Agent 失败了，怎么区分根因与后续症状？
- 推理服务为什么排队，怎样量化调度策略对吞吐、尾延迟和成本的影响？

我的做法是：**先写评测框架，再写被测系统；固定其他变量，只让一个因素变化。**

## 📌 开源项目

四个项目分别对应 RAG、Agent 记忆、Agent 轨迹诊断和推理调度；都带有可复现评测、自测、CI 与报告。

| 项目 | 解决的问题 | 可复现结果（自建语料 / 仿真 / 真实模型复核） | 入口 |
|---|---|---|---|
| **DocLens** | RAG 检索质量体检：分阶段评测、分段归因、消融调优 | 52 条标注用例；特征重排 NDCG@10 0.897，真实 LLM 重排 0.934（3 次重复） | [代码](https://github.com/WXY-294/doclens) <br> [报告](https://wxy-294.github.io/doclens/) |
| **MemoryLayer** | Agent 记忆遗忘、冲突检测与演化链回溯 | 陈旧回答率 0.433 → 0.000；12 条旧记忆降级留存 | [代码](https://github.com/WXY-294/memorylayer) <br> [报告](https://wxy-294.github.io/memorylayer/) |
| **AgentTrace** | Agent 轨迹根因归因与工具描述质量评测 | 模拟器 + 真实模型两套结果：缺参数契约两边都 0%；真实模型下 B/C 完成率 97%/100%，在一次通过样本中冗长描述约多 14% token，而非显著降低成功率 | [代码](https://github.com/WXY-294/agenttrace) <br> [模拟器报告](https://wxy-294.github.io/agenttrace/) |
| **ServeBench** | 推理服务调度、尾延迟与成本压测 | 确定性仿真中，连续批相对静态批吞吐 +60.0%、E2E P99 −46.7%、成本 −35.9% | [代码](https://github.com/WXY-294/servebench) <br> [报告](https://wxy-294.github.io/servebench/) |

> 四个项目均采用 MIT 许可证。多数评测数字来自各自自建语料或确定性仿真；AgentTrace 与 DocLens 另外报告了标注模型名的真实 API 调用结果。这些数字用于方案相对比较，不代表真实生产环境性能。

## 🛠 技术栈

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,python,git,githubactions,bash" alt="Java, Python, Git, GitHub Actions, Bash" />
</p>

`AI Agent` · `RAG` · `LLM Evaluation` · `Agent Memory` · `Tool Use` · `Failure Attribution` · `Real-LLM A/B` · `Inference Scheduling` · `Java` · `Python` · `CLI` · `GitHub Actions`

## 📐 我坚持的工程原则

1. **指标先可信** —— 评测框架必须能检出已知错误，再用它评价系统。
2. **对照只变一个变量** —— 负载、硬件、配置和随机种子固定，结论才能归因。
3. **结果必须可复现** —— 仓库自带语料、评测集、自测和在线报告。
4. **边界要写清楚** —— 明确哪些结论成立、哪些场景不适用。
5. **模拟与真实分开报告** —— 规则模拟器负责离线复现与假设生成；真实模型结果必须单独列出，不能用前者替代后者。

---

## 📫 联系

<p align="center">
  <b>正在寻找 AI / Agent 实习机会</b>
</p>

<p align="center">
  <a href="mailto:2949719173@qq.com"><img src="https://img.shields.io/badge/Email-2949719173%40qq.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email: 2949719173@qq.com" /></a>
  <a href="https://github.com/WXY-294"><img src="https://img.shields.io/badge/GitHub-WXY--294-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub: @WXY-294" /></a>
</p>
