---
description: "~/.copilot の instructions / agents / SKILL を編集・新規作成するときに使う metadata ルールと保存先の既定スコープ。`description` / `applyTo` / `name` / HTML メタ / `syncToGlobal`（公開可否）の SSOT"
applyTo: "**/*.instructions.md,**/*.agent.md,**/SKILL.md"
---

<!-- syncToGlobal: true -->
<!-- author: aktsmm -->
<!-- repository: https://github.com/aktsmm/Agent-Customization -->
<!-- license: CC BY-NC-SA 4.0 -->
<!-- copyright: Copyright (c) 2025 aktsmm -->
<!-- updated: 2026-11-20 -->

# 個人（~/.copilot）資産のメタデータ・保存先運用

`~/.copilot/` 配下の `*.instructions.md` / `*.agent.md` / `SKILL.md` を編集・新規作成するときの metadata ルールと保存先の既定スコープ。

## Scope

- YAML frontmatter、HTML metadata、`syncToGlobal`、保存先の既定だけを扱う。
- 読み込み経路や配置戦略は扱わない。
- workspace 固有の `.github/instructions/**/*.instructions.md`、`.github/copilot-instructions.md`、`AGENTS.md` には持ち込まない。
- 個人用のカスタマイズは、明示指定がなければ `~/.copilot/`（instructions / skills / agents）を第一候補にする
- `*.prompt.md` は Agent Host で読まれないため新規に作らず、skill にする
- 単純なひな型作成では、最小構成で作ってから不足分だけ確認する

## YAML Frontmatter

VS Code が認識する `description` / `applyTo` / `name` は、HTML コメントではなく **YAML frontmatter** に書く。

### `.instructions.md`

- ファイル条件で適用する場合は `applyTo` に対象 glob を書く。
- `description` に用途、`applyTo` にファイル条件を書く。用途による読込への対応は対象hostで確認し、両者をAND条件として扱わない。
- `applyTo` 省略だけで常時ロード・用途限定を断定しない。常時原則と用途別手順は対象hostの配置・適用方法に合わせて分ける

### `.agent.md`

- agent picker の説明は YAML `description` に書く
- `description` は人間向け要約ではなく、モデルの trigger surface として書く
- 必要に応じて `name` / `tools` / `model` などを YAML に書く
- `model` は現在環境で exact display name を確認した場合だけ書く。テンプレートや例では実在名を固定せず、placeholder か省略を使う

### `SKILL.md`

- `name` と `description` は必須
- `name` はフォルダ名と一致させる
- `description` には「何をするか」と「いつ使うか」を両方書く
- 手動でも使う skill では `argument-hint` を書く
- `user-invocable` は原則として明示し、通常は `true` にする
- `user-invocable: false` は `/` メニューに出したくない background skill のときだけ使う
- `disable-model-invocation: true` は手動専用 skill のときだけ使う

## HTML Metadata

以下のメタ情報は YAML frontmatter 直後の HTML コメントに置く。同期・運用向けで、VS Code の `description` ではない。既存メタは削除・改変しない。同期区分の変更だけは対象と理由を示し、明示承認を得てから行う。

- `syncToGlobal`（true / false / 省略）
- `author: ...`
- `repository: ...`
- `license: ...`
- `copyright: ...`

## `syncToGlobal` Rules

- 次をすべて満たすときだけ `syncToGlobal: true` を付ける
  - 汎用的で、他環境に持っていっても安全に動く
  - 環境固有値に依存しない
  - シークレットや認証情報を含まない
- 上記を満たさない file には `syncToGlobal: true` を付けない

## Secret Handling

- 新規作成時は secret / 個人情報 / 環境固有値を直接書かずプレースホルダ化してよい
  - 例: `AZURE_TENANT_ID=<set-in-env>` / `GITHUB_TOKEN=<set-in-env>`
  - 参照が必要な場合は「環境変数/設定で渡す」旨を本文に書く（値は書かない）
- 既存 file に secret / 個人情報 / 環境固有値があれば true にしない。既に true なら同期を止め、区分変更を確認する。false・省略・不明・競合も同期対象外。
- `Sync-UserCustomizations.ps1` は入力直下の全文で true を false より先に探す。本文例による誤分類もあるので、メタと実判定を照合する。true は公開許可ではない。ここでは設定確認までとし、監査・承認を伴う同期は `sync-copilot-customizations` が扱う。

## Minimal Example

```
---
description: "いつ・何に使う instruction か"
applyTo: "**"
---

<!-- syncToGlobal: true -->
<!-- author: ... -->
<!-- repository: ... -->
<!-- license: ... -->
<!-- copyright: ... -->
```

- ローカル専用 file は `syncToGlobal: true` を付けない。
- `SKILL.md` は YAML Frontmatter の規則に従い、自作 skill では `license`、`metadata.author`、同梱する `LICENSE.txt` を保持する。fork 元がある場合は元のライセンスを使う。
