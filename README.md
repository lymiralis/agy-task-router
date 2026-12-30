# agy-task-router (`/route`)

A lightweight native **Google Antigravity** plugin providing a single-entry `/route` slash command that inspects your workspace (or referenced session transcript), chooses the right execution mode, executes in-place when possible, or generates a **chip-safe, ready-to-paste prompt body** for native host engines (`/boost`, `/swarm`, `/goal`, `/teamwork`).

一个面向 **Google Antigravity** 的轻量原生插件，提供统一入口命令 `/route`：自动只读摸清仓库或历史会话现状，能原地闭环的任务直接在当前对话做完；确实需要 `/boost`、`/swarm`、`/goal`、`/teamwork` 时，一轮定型唯一推荐命令并输出**去命令前缀防失效的纯净正文**。

---

## Why This Exists / 解决什么痛点

1. **No more two-step "ask which command + draft prompt → open new chat" friction**  
   Instead of guessing between `/plan`, `/grill-me`, `/boost`, `/swarm`, `/goal`, `/teamwork`, and `/run-workflow`, just type `/route <your rough idea>`.
2. **Fixes the silent plain-text paste misfire in Antigravity App**  
   In Antigravity App, native engines like `/boost`, `/swarm`, `/goal`, and `/teamwork` are activated by the composer **command chip** (selected via `/` + `Tab`), not plain pasted text. Pasting a whole block starting with `/boost ...` silently falls back to a normal single agent. `/route` structurally prevents this by **never embedding `/<cmd>` inside the copyable code block** and reminding you to pick the chip first.
3. **Zero always-on rule bloat**  
   Delivered strictly as an on-demand plugin skill (`+0` bytes to global `AGENTS.md`).

- **告别两段式磨提示词**：拿不准用哪个斜杠命令时只记 `/route` 这 1 个入口，清晰小修直接原地做完，模糊想法按「一次一问」对齐，大改先出带 **Proceed** 审批按钮的计划书。
- **根治粘贴纯文本 `/boost` / `/swarm` 静默失效**：Antigravity App 靠输入框按 `Tab` 选中的命令标签芯片激活宿主重型引擎；`/route` 强制输出**不含命令前缀的纯净正文**并附带选芯片提示。
- **零常驻上下文税**：纯按需触发插件，不膨胀全局规则。

---

## Installation / 安装

```bash
agy plugin install https://github.com/lymiralis/agy-task-router
```

Verify installation / 校验是否生效：

```bash
agy plugin list --json
```

Once installed, type `/route` in any Antigravity App or CLI workspace to invoke it.

---

## How `/route` Works / 工作流与三条轨道

| Track / 轨道 | When Selected / 适用场景 | Behavior / 执行动作 |
|---|---|---|
| **Track A — In-Place**（原地闭环） | Clear single-module bug fixes, Q&A, ambiguous ideas, multi-file plans, batch read-only audits (`run_workflow`), local browser/schedule tasks | Executes directly in the current chat: fixes small issues immediately; interviews 1 question at a time (`/grill-me` cadence) for fuzzy ideas; drafts a reviewable plan with a **Proceed** button (`/plan` cadence) for large changes. |
| **Track B — Native Host Engines**（重型引擎交接） | Deep adversarial audits / tough root causes (`/boost`), clean parallel multi-file edits (`/swarm`), long verifiable loops (`/goal`), multi-day builds (`/teamwork`), or explicit clean-context handoff | Grounds in repo/session facts (supports 8-char or full local session IDs), names **1** optimal command with rationale, reminds you to press `/` + `Tab` for the command chip, and outputs a **prefix-free** copyable prompt body. |
| **Track C — Session Utilities**（会话工具） | Side questions without polluting context (`/btw`), focused context compaction (`/compact <keep>`), or session branching (`/branch-session`) | Gives a direct one-liner command immediately. |

See [docs/slash-commands-guide.md](./docs/slash-commands-guide.md) for the full Chinese decision flowchart and cheat sheet.

---

## Quick Examples / 使用示例

```text
# Fuzzy idea -> 1-by-1 alignment & Proceed plan in the same chat
/route 我想给当前项目加一个本地+云端同步阅读器，还没想好边界

# Clear small bug -> fixes & verifies in-place (never forces a new chat)
/route 翻页器传 0 或超过总页数时会越界，直接帮我查清修掉并跑通单测

# Deep rule conflict audit -> chip-safe /boost prompt body (no leading /boost inside code fence)
/route 我感觉 rules/policy.md 里几条规则互相打架，帮我判断该用什么命令做对抗审计并给提示词
```

---

## Plugin Layout / 目录结构

```text
.
├── plugin.json
├── skills/
│   └── route/
│       ├── SKILL.md
│       └── references/
│           └── command-matrix.md
├── docs/
│   └── slash-commands-guide.md
├── README.md
└── LICENSE
```

---

## Contributors / 贡献者

- **[lymiralis](https://github.com/lymiralis)** — Creator, real-world workflow design & verification
- **[Google Antigravity](https://antigravity.google)** (Gemini 4 Neon) — Co-author, plugin architecture, docs & implementation

---

## License / 协议

Licensed under the **[MIT + No Capture License (MITNC-1.1)](https://github.com/the-shop/mitnc)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.1`). See [LICENSE](./LICENSE) for full terms.
