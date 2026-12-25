# 你好，我是 fore4stwOw2

AI 产品经理方向，关注 **AI Agent 落地与边界**、**RAG 与评测** 和 **业务流程自动化**。习惯从真实业务流程出发做东西：先跑通一条最小链路，再用评测和复盘验证它是否真的有效。

## 代表项目

### [ops-monitor-agent-case](https://github.com/fore4stwOw2/ops-monitor-agent-case) · 异常日志值守 Agent（案例复盘）

脱敏后的公开案例：只读巡检 + 错误聚类 + 按需 LLM 归因。每 30 分钟巡检两个异常标签，按「状态码 + 终态 + 归一化原因」聚类成错误种类，只有首次出现的新种类才调用 LLM 归因并通知，归档到多维表格与本地知识库。只读在请求层白名单强制、外部写入幂等、中断缺口显式记录。已运行 1,489 轮巡检、识别 748 个错误种类，187 项监控测试通过。`案例` · `MIT`

### [semi-auto-job-apply](https://github.com/fore4stwOw2/semi-auto-job-apply) · 半自动求职投递

用原始 Chrome DevTools Protocol 驱动本机已登录的浏览器，在 BOSS 直聘 / 猎聘 / 智联上完成搜索 → 读 JD → 打招呼 → 发针对性介绍语 → 读回复。每个动作是独立脚本，由人或 Agent 按批编排，不做无人值守的批量投递。`JavaScript` · `MIT`

## 早期作品（已归档）

- [cost-aware-kb-qa](https://github.com/fore4stwOw2/cost-aware-kb-qa) · 成本感知的知识库问答：RAG + 双档分级路由 + 评测集驱动，省 37.6% 成本 / 路由准确率 96.3% / 零瞎编
- [flowpilot-onboarding-ai](https://github.com/fore4stwOw2/flowpilot-onboarding-ai) · FlowPilot 新员工 AI 知识助手：RAG 三层策略 + 评测驱动，80 条评测通过率 87.5%
- [naoshengyun-video-skills](https://github.com/fore4stwOw2/naoshengyun-video-skills) · 视频生成 MCP Skills：两个零依赖的 MCP server，兼容 Claude Desktop、Codex 等宿主
- [sub2-monitor-dashboard-plugin](https://github.com/fore4stwOw2/sub2-monitor-dashboard-plugin) · 错误热力矩阵：飞书多维表格仪表盘自定义插件，ECharts 绘制

## 关注方向

RAG 与评测 · AI Agent 落地与边界 · 业务流程自动化 · 产品经理方法论
