---
description: "セキュリティガイドライン（機密情報、外部API、入力検証）"
applyTo: "**"
---


<!-- syncToGlobal: true -->
<!-- author: aktsmm -->
<!-- repository: https://github.com/aktsmm/Agent-Customization -->
<!-- license: CC BY-NC-SA 4.0 -->
<!-- copyright: Copyright (c) 2025 aktsmm -->

# Security Instructions

コード生成・ファイル操作・外部サービス利用時の最小セキュリティルール。

## Secrets

- API キー、パスワード、トークン、接続文字列をコードやドキュメントに書かない。
- `.env`、秘密鍵、証明書、シークレットを Git に追加しない。例外は、本人が秘密の保管先として明示的に許可した private / internal repo だけ。その場合も commit 前に visibility が PUBLIC でないことを確認し、その repo を public にしない・公開同期 / public fork / 公開 mirror の対象にしない。
- 機密値は環境変数や Key Vault / GitHub Secrets / Secret Manager などから取得する。
- `.gitignore` に `.env*`, `*.pem`, `*.key`, `secrets/` などを含める。

## Dependencies

- 新しい外部ライブラリは、ライセンスと既知脆弱性を確認する。
- 必要なら `npm audit`、`pnpm audit`、`pip-audit`、`dotnet list package --vulnerable` を使う。
- リスクの高い依存を追加する場合は、代替案や必要性を説明する。

## External APIs

- API 権限は最小スコープにする。
- レート制限がある API ではリトライやバックオフを考慮する。
- ユーザー向けエラーにスタックトレース、内部 URL、秘密情報を出さない。
- 認証ヘッダーや token を付けて取得する URL が本文・HTML・API 応答などの外部データ由来なら、送信先ホストを許可リストで確認し、認証情報を付けたままリダイレクトを追わない。

## Input and Paths

- ユーザー入力や外部データは、SQL / command / XSS injection を想定して検証する。
- ファイルパスはディレクトリトラバーサルを防ぐ。`..` や絶対パスの扱いに注意する。
- 生成物にローカル絶対パスや個人情報を埋め込まない。tenant/subscription/resource名等の環境識別子はsecretと同一視せず、private repo内の画像では許容するが、外部共有時は公開範囲に応じてマスクする。
- 他者を紹介する公開向け文面（イベント案内、登壇者紹介等）は、フォームや名簿に所属・実名・肩書が揃っていても、本人が公開用に指定した表記（スピーカーネーム等）に含まれる範囲だけを使う。指定表記にない所属・本名は補わない。
- 他者・顧客端末で実行する配布スクリプトでは、既存実行ファイルの変則起動（`ELECTRON_RUN_AS_NODE=1` によるエディタ流用等）など EDR で LOLBin 検知され得る手法を使わず、標準ランタイムまたはサーバー不要の静的出力を使う。

## Git Safety

- 公開リポジトリへ同期する前に、秘密情報・顧客情報・個人環境情報が含まれないか確認する。
- 秘密を含む repo の visibility を public へ変える操作はしない。履歴に残った秘密は削除コミットでは消えないため、公開が必要なら履歴を引き継がない別 repo を作る。
