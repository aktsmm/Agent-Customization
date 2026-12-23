---
description: "Agent Host（Copilot CLI harness）と Copilot CLI が instructions / skills / agents / MCP を読み込む場所と、個人・ワークスペース資産の置き場所の判断基準"
applyTo: "**/*.instructions.md,**/*.agent.md,**/*.toolsets.jsonc,**/SKILL.md,**/copilot-instructions.md,**/AGENTS.md,**/mcp-config.json"
---

<!-- syncToGlobal: true -->
<!-- author: aktsmm -->
<!-- repository: https://github.com/aktsmm/Agent-Customization -->
<!-- license: CC BY-NC-SA 4.0 -->
<!-- copyright: Copyright (c) 2025 aktsmm -->
<!-- updated: 2026-11-20 -->

# Copilot 読み込みルール

資産が「どこから読まれるか」と「どこに置くか」を判断するための整理。VS Code の Agent Host と Copilot CLI は同じ Copilot 用フォルダを読む。

## 検出・適用される file

| ファイル | スコープ | 備考 |
| --- | --- | --- |
| `$HOME/.copilot/copilot-instructions.md` | 個人 | 常時ロード。短く保つ |
| `$HOME/.copilot/instructions/**/*.instructions.md` | 個人 | 再帰的に検出する。Copilotでは `applyTo` でファイル適用を指定する。省略時の組込みは対象harnessで確認し、Localの用途別読込と混同しない |
| `.github/copilot-instructions.md` | ワークスペース | repo-wide の短い原則 |
| `.github/instructions/**/*.instructions.md` | ワークスペース | `applyTo` 付きの scoped rule |
| `AGENTS.md` | ワークスペース | agent / workflow の入口 |
| `CLAUDE.md` / `GEMINI.md` | 互換 | 互換 file |

- `*.prompt.md` は Agent Host では読まれない。再利用する workflow は skill にする
- `description` によるタスク関連度の選別はLocal向けに説明された仕様とし、Copilot / CLIでも同じ挙動になるとは推測しない。Localでは `applyTo` と別の読込経路であり、AND条件ではない
- ファイルの検出、要求への組込み、指示への準拠を別状態として確認する。仕様の確認だけで実際の読込を検証済みにしない
- VS Code の `chat.instructionsFilesLocations` / `chat.agentFilesLocations` は追加探索先としてサポートされ、検出したファイルをeditorがAgent Hostへ転送する。CLI単体はVS Codeの探索設定を引き継がないため、nativeなharnessフォルダを優先する
- `chat.agentSkillsLocations` は非推奨。skillは追加探索先を増やさず、対象harnessのnativeフォルダを使う
- 追加ディレクトリを CLI に読ませるときは `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` を使う

## 明示的に呼んだときだけ読まれる file

| ファイル | 呼び出し方 | 備考 |
| --- | --- | --- |
| `$HOME/.copilot/skills/*/SKILL.md` | `skill` ツール、`/名前` | 個人 skill |
| `.github/skills/*/SKILL.md` | 同上 | ワークスペース skill |
| `$HOME/.copilot/agents/*.agent.md`、`.github/agents/*.agent.md` | agent 名の指定 | エージェント定義 |
| `$HOME/.copilot/references/**` | 用途に合う入口からファイルパスを指定 | 自動ロードされない個人用参照メモ |

- 都度呼び出し専用にする skill は frontmatter に `disable-model-invocation: true` を付ける。`/名前` でのみ実行され、モデルは関連性で自動読み込みしない

## MCP

- 個人の MCP は `$HOME/.copilot/mcp-config.json`（`mcpServers`）に置く。VS Code 側の `mcp.json` と二重定義しない
- 秘密値は `env` に直書きせず `"${ENV_NAME}"` で User 環境変数を参照する。環境変数を追加・変更したあとは VS Code を完全に再起動する
- remote の OAuth は、既定の VS Code client が事前承認されていないサーバー（例: Work IQ の `AADSTS65002`）では、flat なキー（`oauthClientId`、`oauthPublicClient`、`auth.redirectPort`）で client を固定する。VS Code 形式の `oauth: {clientId}` は migration で自動変換されない
- MCP 設定を変えても既存セッションの tool catalog は直ちに更新されない。再読み込みか新しいセッションで、必要な tool が公開されたことを確認する
- Windows の stdio MCP が `lifecycle negotiation did not complete`（60 秒タイムアウト）で起動しないときは、`command: "npx"` の直書きを疑い、`command: "cmd"`、`args: ["/c", "npx", ...]` に変える（`npx.cmd` を直接起動すると即終了し、ホストが応答を待ち続けることがあった）。`initialize` を stdin へ送る probe で応答を確認し、`tools: []` の server は無効なので起動確認の対象にしない
- HTTP MCP を直接診断するときは `initialize` → `notifications/initialized` → `tools/list` / `tools/call` の順にし、認証情報と session ID の値を出力・保存しない
- リモート GitHub MCP の追加 toolset は HTTP header `X-MCP-Toolsets: default,<toolset>` で有効化する。`github_support_docs_search` は remote-only で `default` には含まれない

## Agent の tools

- `.agent.md` の `tools:` に書く VS Code のツール ID（`read/readFile`、`execute/runInTerminal` など）や MCP 名（`workiq/*` など）は Agent Host で通る保証がない。変更したら `/agent` で実効ツールを確認する
- MCP の指定は実際のサーバー名（`workiqLocal`、`workiqCloud` など）に合わせる
- `*.toolsets.jsonc` の `"tools"` は toolset 側の短い ID（例: `execute`, `read`）を使い、agent frontmatter の一覧をそのまま移植しない

## 配置の判断基準

| 内容 | 配置先 |
| --- | --- |
| すべての会話に効く個人の短い原則 | `$HOME/.copilot/copilot-instructions.md` |
| 個人の詳細ルール | `$HOME/.copilot/instructions/**` |
| 個人の手動参照メモ | `$HOME/.copilot/references/**` |
| 個人の再利用 workflow | `$HOME/.copilot/skills/` |
| repo-wide の短い rule | `.github/copilot-instructions.md` |
| 特定ファイル群に効く rule | `.github/instructions/**/*.instructions.md` |
| 特定の workflow / task | `.github/agents/` または `.github/skills/` |

- `$HOME/.copilot` は直接編集可。skill の正本は private skills repo。公開対象の instructions の正本は公開 repo の `.github/instructions/`。作業コピーの編集は同期・公開の許可ではない。instructions は `syncToGlobal` が明示的に true で、機微情報がなく、同期先・差分を監査し承認された範囲だけ反映する。false・省略・不明・判定の競合は保留する。

## References

Verified: 2026-10-18。URL は仕様更新の確認用で、実行に必要なルールは本文を正本とする。

- VS Code: Migrate customizations to the Copilot harness: https://code.visualstudio.com/docs/agent-customization/migrate-customizations
- VS Code custom instructions reference: https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference
- VS Code Agent Skills: https://code.visualstudio.com/docs/agent-customization/agent-skills
- GitHub Copilot CLI custom instructions: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
- GitHub Copilot CLI MCP servers: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
- GitHub MCP toolsets: https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/provide-context/use-mcp-in-your-ide/configure-toolsets
