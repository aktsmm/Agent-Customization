---
description: "Git の公開同期ポリシー（repo visibility、.github/.vscode の公開判断、公開済み時の対応）"
---
<!-- syncToGlobal: true -->
<!-- author: aktsmm -->
<!-- repository: https://github.com/aktsmm/Agent-Customization -->
<!-- license: CC BY-NC-SA 4.0 -->
<!-- copyright: Copyright (c) 2025 aktsmm -->
<!-- updated: 2026-08-16 -->

# Git Publish Policy

公開同期、repo visibility、`.github` / `.vscode` の扱いを決めるときのルール。

## Decide Visibility First

- 最初に「この repo は `.github` を公開運用する目的か」を判定する。
- 判定できなければユーザーに質問する。
- 既定は非公開: `.github` / `.vscode` は通常追跡しない。

## Persist the Decision

- 初回確認結果は対象 repo で `git rev-parse --git-path info` が返すディレクトリの `repo-visibility-policy.json` に保存する。linked worktree では `.git` はファイルで、info は共有される。
- 参照キーは `origin URL` 推奨。
- 方針変更の明示指示がない限り、同じ質問を繰り返さない。
- `.git/info/` 配下は Git 管理外なので、追加の ignore 設定は不要。

## Non-Public Mode

- 全体を除外するなら `.gitignore` に `/.github/` と `/.vscode/` を追加する。追跡済みには効かないため、追跡を止める対象だけ `git rm --cached -- <path>` で外し、実ファイルは残す。
- 公開に必要で承認済みの workflow・automation・運用メタデータだけを例外にする。例：`ci.yml` だけなら `/.github/` の代わりに次を順に書く。親を除外したまま子だけ再包含はできない。

```gitignore
/.github/*
!/.github/workflows/
/.github/workflows/*
!/.github/workflows/ci.yml
```

- private/internal repo内だけで使う画面証跡は、tenant/subscription/resource等の環境識別子をマスク必須にしない。public repoまたは外部共有ではマスクし、visibilityに関係なくsecret・token・資格情報を含めない。

## Internal Notes in Public Repositories

- 内部メモ、cross-repo handoff、調査下書き、監査途中資料を public repo の tracked tree に作らない。
- 内部成果物は Git のメタデータ領域（`git rev-parse --git-path info` で特定）か、repo が指定した ignore 済みの作業ツリー内ディレクトリに置く。
- 作業ツリー内の候補だけ、書く前に `git check-ignore -q -- <path>` の終了コード 0 を確認する。Git のメタデータ領域にはこの検査を適用しない。
- commit / push 前は `git status --short` の未追跡 document を用途分類し、内部資料を公開差分へ混ぜない。

## If Already Published

- 通常は「今後同期しない」対応で十分（履歴は残す）。
- 履歴から削除するのはユーザーの明示指示があるときだけ。
- 履歴改変時はバックアップを取ってから `git filter-repo` + `force push` を実施し、共同開発者へ再同期手順を案内する。
- 必要ならシークレットを失効・再発行する。