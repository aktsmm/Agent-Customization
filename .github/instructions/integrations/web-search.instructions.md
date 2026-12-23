---
description: "Web 検索・ページ取得の tool 選択と参照優先順位ルール"
applyTo: "**"
---

<!-- syncToGlobal: true -->
<!-- author: aktsmm -->
<!-- repository: https://github.com/aktsmm/Agent-Customization -->
<!-- license: CC BY-NC-SA 4.0 -->
<!-- copyright: Copyright (c) 2025 aktsmm -->
<!-- updated: 2026-12-15 -->

# Web Search Instructions

一般の Web 検索・取得、公式 Docs と他社記事・コミュニティ情報・リリースノートの併用に適用。Microsoft / Azure / M365 中心なら `microsoft-docs` を使う。

## Core Rules

- Search は候補 URL の探索、Fetch は既知 URL の本文取得。重要な結論は元ページで確認し、仕様・制限・サポート・廃止・価格・セキュリティをスニペットで断定しない。AI 要約やまとめ記事の引用・提供状況も原典で検索し、該当文がなければ「確認できず」とする。
- 公式ドキュメント、公式ブログ、公式リリースノート、標準仕様を優先する。非公式ブログや Q&A は補助根拠に留める。
- URL 到達性チェックで `HEAD` が 400 / 405 でも即リンク切れと断定しない。`GET` で再確認してから判定する（短縮 URL や一部サイトは HEAD 非対応の場合がある）。
- 静的取得（`web_fetch`・HTTP の本文）に出ない UI 部品（登録欄・ログイン後の表示・スクリプト描画）は「無い」の証拠にしない。実ブラウザの描画後の画面で確認してから報告する（イベントページの登録欄は、本文取得では出なかったが実画面には表示されていた）。
- 記事サイトの HTML から本文が取れないとき（広告スクリプトに埋もれる等）は、公開 API を試す（例: Qiita の `https://qiita.com/api/v2/items/<id>`、認証なしで全文が取れた）。
- 最新性が重要な話題では、検索・取得した日付と情報の限界を明記する。
- 外部情報を根拠にした回答では、URL を明記する。

## Provider Priority

1. GitHub / GitHub Enterprise の機能、API、リポジトリ、Issue / PR、Actions、セキュリティ機能を調べるときは GitHub MCP を第一候補にする。公式 Docs は `github_support_docs_search`、リポジトリや Issue / PR の調査は対応する GitHub MCP tool を使い、MCP または必要な toolset が利用できない場合だけ GitHub 公式 URL の直接取得、次に汎用 Web 検索へ進む。変更を伴う操作やローカル未展開の軽微な取得は `gh`（`gh api`）を使う。
2. Microsoft / Azure / Microsoft 365 関連は Microsoft Learn MCP（`microsoft_docs_search` など）を優先する。新機能、GA、Preview、Retirement は `mrc-mcp` の Azure Updates / M365 roadmap ツールを使う。
3. OpenAI / ChatGPT / Codex / OpenAI API 関連は `openaiDeveloperDocs`（OpenAI Docs MCP）を優先する。利用不可または公式 Docs 外の情報が必要な場合は、OpenAI 公式 URL を直接取得してから汎用 Web 検索へ進む。
4. Anthropic / Claude / Claude Code / Anthropic API 関連は、Platform Docs には `anthropicDocs`、Claude Code Docs には `claudeCodeDocs` を優先する。利用不可または公式 Docs 外の情報が必要な場合は、Anthropic 公式 URL を直接取得してから汎用 Web 検索へ進む。
5. 公開 X 投稿は FxTwitter API v2（X Corp. 非公式の第三者サービス）を1回だけ試してよい。キーワード検索は `GET /2/search?q=<URL-encoded-query>&feed=latest&count=<1-100>`、既知の投稿 URL は `GET /2/status/{id}`。HTTP 成功かつ JSON `code: 200` のときだけ採用する。失敗（429、404、503、タイムアウト、`code` が 200 以外）したら再試行せず、クエリを変えて同じ API を叩かず、汎用 Web 検索または許可済みブラウザへ切り替える。成功した検索の次ページだけ、既存の件数上限内で `cursor.bottom` を使ってよい。認証情報は渡さない。非公開・削除済み・大量継続収集には使わない。出典は原 X URL とリンク先の一次情報で確認する。空振りは不存在の証拠にしない。
6. 汎用 Web 検索は `brave-search` MCP（`brave_web_search` など）を優先する。失敗時は Fallbacks に従う。
7. 既知の公式 URL がある場合は、検索を挟まず `web_fetch` で直接取得してよい。

## Fallbacks

- [Brave の 429](https://api-dashboard.search.brave.com/documentation/guides/rate-limiting) は秒間制限 `RATE_LIMITED` だけ、一般の再試行上限の例外として失敗した同じ query を直列で最大2回再試行する（初回込み3回、並列実行直後も同じ）。待ちは順に1秒・2秒以上。各応答で `X-RateLimit-Reset` の先頭値（秒）がそれより長ければ従う。成功時は終了。月間上限 `QUOTA_LIMITED`、原因不明の429、待機不能、上限到達なら理由と再開条件を示して停止。429を別経路で回避しない。
- Brave MCP 自体が起動しない場合は環境変数 `BRAVE_API_KEY` で Brave Search API を直接呼ぶ（`X-Subscription-Token` ヘッダー、キーは出力・ログに出さない）。重要な判断は元ページを Fetch して確認する。

- DuckDuckGo HTML は bot 判定の人間確認ページが返るため使わない。確認ページの突破も試みない。
- Brave で候補が足りない場合に限り、組み込みの `web_search` が利用できるホストでは read-only の URL 収集専用に使う。build / test / install / deploy / format / mutation には使わない。
- 既知 URL の Fetch がブロック・タイムアウト・利用不可なら、PowerShell では `Invoke-WebRequest -Uri <url> -Method Get -OutFile <tmp> -PassThru`（HTTP 状態・転送先・本文を同時確認）、失敗時は `curl.exe -L --fail -o <tmp> <url>` の順。TLS 検証は切らず、両方失敗なら未検証。
- 日本語・大容量ページ・バイナリは stdout に流さず `-OutFile` / `-o` で一時保存。UTF-8・期待する本文・サイズ・終端、重要時は別経路のバイト数かハッシュも照合し、一時ファイルを削除する。
- フォールバック手順を追加・変更したタスクは、構文や diff だけで完了扱いにせず、実在ページでその経路を実行する。文字コードや応答サイズが論点なら、日本語ページと大容量ページを少なくとも 1 件ずつ試す。

## Reporting

- Web 検索を使った場合は、使用した provider と fallback の有無を簡潔に示す。
- 検索できず Fetch だけ行った場合は、「Web 検索」ではなく「既知 URL の取得」と表現する。
- 重要な主張は、可能なら 2 件以上の独立した信頼できるソースで確認する。
- 検索プロバイダーが失敗した場合は、失敗した方法、代替した方法、残る不確実性を短く報告する。