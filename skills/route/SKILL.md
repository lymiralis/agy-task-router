---
name: route
description: >-
  Single-entry task router and chip-safe prompt builder (/route). Use when
  invoked via /route, or when the user asks which Antigravity slash command to
  use or asks to draft a new-conversation prompt for /boost, /swarm, /goal, or
  /teamwork. Don't trigger for ordinary Q&A, direct code edits where no routing
  was requested, or turns where the user already invoked /boost, /swarm, /goal,
  /plan, or /teamwork.
---

# 任务自动路由与防失效提示词生成（`/route`）

目标：用户只需记 `/route` 这 1 个入口，自动判断「能原地直接做完」还是「必须上宿主重型引擎」，避免反复问命令、滥用多代理，并彻底杜绝粘贴纯文本 `/boost` 或 `/swarm` 导致静默失效的坑。

## 第一步：静默只读摸底（≤ 10 秒）

- 先只读核查当前工作区根 `AGENTS.md`（若存在）与 `git status -sb`。
- 若用户提到具体文件、规则集或历史会话 ID（8 位短前缀或完整 UUID），直接只读定位 `~/.gemini/antigravity/brain/<id前缀>*/.system_generated/logs/transcript.jsonl` 提取真实问题、受保护文件与校验命令，不靠猜。
- 在确认进入「轨道 A 原地执行」之前，**严禁修改任何文件**。

## 第二步：唯一分流决策

详细对比与各引擎槽位见 [references/command-matrix.md](./references/command-matrix.md)，严格只选 **1 条**轨道，不抛多个候选让用户二选一：

### 轨道 A — 原地闭环（默认优先，严禁无故要求新开对话）
满足以下任一条件，**直接留在当前对话执行**，不输出「新开对话提示词」；**例外**：若用户明确要求「整理好去新开干净对话」/ 指定某个重型命令，或当前长对话上下文已明显臃肿需要交接，直接改走轨道 B 打包纯净正文：
- **清晰单点小修 / 单模块 bug / 常规问答**：1 句说明「无需额外重型命令」，按全局规则直做/先报门禁直接原地排查、修改并自验（用户若已明确「不用报开工蓝图/直接修」，立刻原地改完跑测，不输出提示词模板、不调 `swarm`）。
- **需求发散、边界未定（内置 `/grill-me` 节奏）**：代码或日志能查到的事实自己先查、绝不问人；仅针对未拍板的关键决策，每次用 `ask_question` 只问 **1 题**（纯技术题可附推荐项，主观产品/审美题不标推荐），逐题对齐收口后再动手。
- **大改、多模块改造或架构取舍（内置 `/plan` 节奏）**：严格先只读摸底、获批前不改任何代码；生成带 `UserFacing: true` 与 `RequestFeedback: true` 的计划书 Artifact（侧边栏可逐行批注并带 **Proceed** 按钮），等用户确认后再原地执行。若需求既模糊又涉大改，先逐题收口再出该计划书。
- **批量只读审计 / 多文件扇出流水线**：直接在本对话使用 `run_workflow`。
- **专项工具**：无登录本地页验证走 `browser`（登录态网页仍守全局规则走 Chrome DevTools MCP）；定时提醒走 `schedule`；后台常驻定时走 `automation`；显式沉淀走规则/Skill 沉淀流。

### 轨道 B — 宿主原生重型引擎（`/boost` / `/swarm` / `/goal` / `/teamwork`）
仅当任务确实需要宿主底层专属管道时才切入本轨道：
- **`/boost`**（深而难）：跨条款规则冲突对抗审计、诡异并发/竞态/根因排查、紧耦合精密重构（需要 Solver → Breaker 多轮对抗验证）。
- **`/swarm`**（广且可拆）：多个互不冲突的文件/模块可并行修改 + 需要独立 `` `@verifier` `` 核 Diff（单点小修严禁选 `/swarm`）。
- **`/goal`**（长跑死磕）：单主线耗时长、需要反复跑测修到客观验收清单全绿，防止中途交权。
- **`/teamwork`**（多日大工程）：从零建完整子系统/跨仓迁移，需要立项访谈与独立项目目录。

**轨道 B 强制输出规范（防芯片失效，逐条遵守）**：
1. **唯一结论**：1 行给出推荐命令（如 `推荐命令：/boost`）+ 1 句说明为何不选相邻命令（如为何 `/boost` 而非 `/swarm`）。
2. **启动指引（必写）**：明确提醒用户：
   > 新开对话 → 在输入框手动输入 `/<命令名>` 并按 **`Tab`** 选中命令标签芯片 → 粘贴下方正文发送（切勿把命令文本整段粘贴，否则无法激活宿主原生引擎）。
3. **纯净可复制正文（1 个代码块）**：
   - **硬铁律**：代码块内部**严禁**出现开头的 `/boost`、`/swarm`、`/goal`、`/teamwork` 前缀，第 1 行必须直接是任务正文。
   - 正文必须落实第一步读到的真实文件路径、当前基线、禁碰边界（如受保护文件、先只读报方案再获批改）与可运行验收标准，不写空洞占位符。

### 轨道 C — 会话管理工具（1 行即走）
- 聊到一半插问旁路细节、不想污染上下文 → 提示用 `/btw <问题>`。
- 上下文快满需压缩 → 给出带保留焦点的 `/compact <保留结论 + 下一步>`（禁裸敲 `/compact`）。
- 需从历史某轮分叉试另一路 → 提示用 `/branch-session`。

## 输出约束

- 中文简洁直给，轨道 B 全篇控制在 1 屏以内；不堆砌无关方法论长文。
- 轨道 A 直接执行交付时，遵守全局简洁交付规范（按功能效果说清改了什么、验了什么、是否未提交）。
