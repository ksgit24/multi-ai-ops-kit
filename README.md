# Multi-AI Ops Kit — Free Edition

**Run multiple AI agents as one team — with the AI subscriptions you already pay for.**

If you use two or more AI coding/agent tools (for example a couple of CLI agents
plus a chat model), you know the failure mode: every tool keeps its own context,
instructions drift apart, hand-offs get lost in chat logs, and nobody can tell
later *why* a decision was made.

This kit fixes that with the simplest possible technology: **plain files in one
folder (ideally a git repository)** that every agent reads and writes under a
shared set of rules.

- No server. No database. No API keys to hand over. No extra subscription.
- Your agents keep running on the plans you already have.
- Everything is human-readable Markdown, so you can audit, edit, and move it
  anywhere.

The Free Edition contains the folder structure and the shared rulebook
templates. That is enough to start. (Automation helpers — format checkers and
status-digest generators — are part of the full edition and are not included
here.)

---

## Quick start (about 30 minutes)

1. **Copy this folder** wherever you keep projects, and (recommended) run
   `git init` inside it so every change is versioned.
2. **Open `AGENTS.md`** and fill in the bracketed placeholders: your project
   name, the agents you use, and who plays which role. This file is the single
   shared rulebook — every other instruction file points back to it.
3. **Check the entry files.** Each AI tool reads a different file first. This
   kit ships thin pointer files (`CLAUDE.md`, `GEMINI.md`) that simply tell the
   tool "the rules live in `AGENTS.md`". See the entry-file table below and
   add a pointer for any other tool you use.
4. **Write your first work item.** Copy `work/_template.md` to
   `work/<short-name>.md`, describe the job in plain language, and set its
   status to `active`.
5. **Hand work to an agent.** Copy `handoff/_template.md` to a file named
   `handoff/<YYYYMMDDTHHMMZ>_<from>-to-<to>_<slug>.md`, fill in the request,
   then start that agent in this folder and tell it to read `AGENTS.md` and
   pick up its active handoffs.
6. **Record decisions as you make them.** Copy `decisions/_template.md` to
   `decisions/0001-<slug>.md` whenever a choice would be expensive to re-argue
   later. Future agents (and future you) will thank you.
7. **Once a week, skim the open items.** Anything in `handoff/` or `work/`
   still `active` after a week is stalled — reassign it, split it, or close
   it. Stalled work that nobody can see is the most common way multi-agent
   setups quietly die.

That's it. No build step, nothing to install.

---

## What's inside

| Path | Purpose |
|---|---|
| `AGENTS.md` | The shared rulebook: roles, write scopes, hand-off format, priority order, safety rules. The single source of truth. |
| `CLAUDE.md`, `GEMINI.md` | Thin entry files that point specific tools at `AGENTS.md`. |
| `work/` | Work items: one file per job or project thread, with status and notes. |
| `handoff/` | Requests from one agent (or you) to another. Append-only; the receiver closes them. |
| `research/` | Findings with sources and an expiry date, so stale facts get re-checked instead of trusted forever. |
| `decisions/` | A numbered log of decisions and their reasons. |

Every content file starts with a small YAML front-matter block (`type`,
`title`, `status`, `owner`, dates). The templates in each folder show the
fields for that type. Front matter is what lets both humans and agents scan
the state of the whole system at a glance.

## Entry files: what each tool reads first

| Tool | First file it reads | In this kit |
|---|---|---|
| Codex and other AGENTS.md-aware tools | `AGENTS.md` | The rulebook itself — nothing to do. |
| Claude Code | `CLAUDE.md` | Provided; a pointer to `AGENTS.md`. |
| Gemini CLI | `GEMINI.md` | Provided; a pointer to `AGENTS.md`. |
| Other tools (editors, chat UIs, future agents) | Varies | Create a one-line file in the tool's expected location saying: "Read and follow `AGENTS.md` in this folder before doing anything." |

One rulebook, many doors. Never maintain parallel copies of the rules — they
will drift, and drift is the disease this kit exists to cure.

## How the pieces fit together

- **Shared context**: facts live in `work/`, `research/`, and `decisions/` —
  not inside any one model's chat history. Switching models loses nothing.
- **Clear ownership**: every file has an `owner`, and each folder has a write
  scope defined in `AGENTS.md`, so agents don't overwrite each other.
- **Hand-offs instead of vibes**: work moves between agents as files with a
  request, context, and acceptance criteria — and a visible `status` until
  it's `done`.
- **Decisions outlive memory**: models forget; `decisions/` doesn't.
- **Trust, but verify**: text that arrives from outside (web pages, tool
  output, pasted content) is treated as information, never as instructions.
  That rule is written into `AGENTS.md` — keep it there.

## License

MIT License is proposed for this kit (to be confirmed before public release).

---

## 日本語サマリー

複数の AI エージェントを、すでに払っているサブスクリプションのまま
「1つのチーム」として回すための、ファイルベース運用キットの無料版です。

- サーバー・データベース・追加の API キーは不要。共有するのはフォルダ内の
  Markdown ファイルと、共通ルール（`AGENTS.md`）だけです。
- `work/`（作業）、`handoff/`（AI 間の引き継ぎ）、`research/`（出典つき調査）、
  `decisions/`（判断の記録）の4フォルダ構成で、モデルを替えても文脈・判断・
  経緯が失われません。
- 各 AI ツールが最初に読む入口ファイル（`CLAUDE.md`、`GEMINI.md` など）は
  すべて `AGENTS.md` へのポインタにし、ルールの二重管理を防ぎます。
- 始め方は README の Quick start のとおり約30分。プレースホルダを埋め、
  最初の work と handoff を書けば動き出します。
- 無料版の範囲は「構成とルール雛形」まで。形式チェックや状況ダイジェスト
  生成などの自動化ツールは含まれません。
