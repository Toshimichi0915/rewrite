# rewrite

文章を読みやすく書き直すための共通 Agent Skill です。

## 概要

- プログラミングに関する文章では、コードの詳細な記述をできるだけ省き、ユーザーから見た挙動の違いを説明する。
- 理解が難しい挙動は後に書き、前の説明を踏まえれば理解できる順序にする。
- 説明が難しい場合は例を出す。

## インストール

### CLI で導入（推奨）

```bash
npx skills add <owner>/rewrite
```

### 手動で配置

`skills/rewrite/` ディレクトリを、利用しているエージェントのスキル配置先へコピーします。

| エージェント | プロジェクト単位 | グローバル（個人用） |
| :--- | :--- | :--- |
| Codex / Cursor / GitHub Copilot / Antigravity | `.agents/skills/rewrite/` | `~/.agents/skills/rewrite/`（Antigravity は `~/.gemini/config/skills/rewrite/`、Cursor は `~/.cursor/skills/rewrite/`） |
| Claude Code | `.claude/skills/rewrite/` | `~/.claude/skills/rewrite/` |

## ライセンス

[MIT](./LICENSE)
