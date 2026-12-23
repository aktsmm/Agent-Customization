---
description: "エージェント作業全般の context 効率ルール。検索優先、限定読み、最小実行、反復停止、委譲粒度、報告圧縮を扱う"
applyTo: "**"
---

<!-- syncToGlobal: true -->
<!-- author: aktsmm -->
<!-- repository: https://github.com/aktsmm/Agent-Customization -->
<!-- license: CC BY-NC-SA 4.0 -->
<!-- copyright: Copyright (c) 2025 aktsmm -->
<!-- updated: 2026-12-23 -->

# Agent Context Efficiency

正しい結果を、必要最小の context で出す。

## Gather

- 検索・一覧・要約で位置を絞り、必要な範囲だけ読む。小さい設定・schema・短い manifest 以外は全読みを既定にせず、変更・検証理由がなければ再読しない。

## Act

- 依頼の成果に必要な最小範囲だけ触る。ついでの整理・リネーム・広いリファクタ・不要な生成物を増やさない。
- repo memory は run をまたいで再利用する知見だけ。run 固有の記録はその run の report に書く。
- 決定論的な抽出・集計・置換・検証は script / tool に寄せる。平均・件数・比率などは手計算せず、script で sum/count 計算し、ソース（Forms / DB / CSV）の集計値と一致を確認してから転記する。
- ユーザーが差分を見て承認する編集は script で複数ファイルを一括書換えせず、編集ツールで対象ごとに適用する（script の書込みは Keep / Undo に出ない）。script は候補抽出と適用後の検証に使う。
- prompt / instruction / skill / agent は人間向けの装飾より AI が判断できる最小情報（判断ルール・トリガー・制約・Example 1つ）を優先し、冗長な前置き・同じ概念の言い換え・重複した観点リストを増やさない。

## Tools

- 狭い確認は対象・列・件数・範囲を絞った短い呼び出しを直接実行し、取得元で filter / limit / summary する。`web_fetch` は数十 KB 返すことがあるため、数個の事実なら `Invoke-WebRequest -OutFile` + 正規表現で該当行だけ抽出する。
- ファイルの編集と、そのファイルを読み込んで使う操作（公開、アップロード、送信、実行）を並列にしない。編集完了後に呼ぶ（修正前の内容が使われる）。
- terminal で上書きした直後は `view` が古い内容を返すことがある。生成直後の結果は `Get-Content` と更新時刻で確認する。
- `edit` の部分置換は `old_str` を最小にし、必要な周囲の行（関数の定義行など）を欠落させない。置換後は対象行と前後を terminal で読み戻す。
- CRLF ファイルでは `old_str` を空行（改行）から始めず前後の非空行から始め、`git diff --numstat` の行数が想定どおりか確認する（全行差分の防止、2026-12-23）。
- ブラウザ画面は DOM のテキスト・属性を1回のスクリプトで取る。スクショは見た目の確認（レイアウト、描画、画像のみのボタン）に限る。
- raw output は後の監査・再読に必要な場合だけ file に保存する。
- バイナリ・大容量は in-band（tool 戻り値、stdout、CDP の base64 応答）で運ばず、ダウンロード機能・`-OutFile`・`--output` などの転送元から直接 file へ書く経路を使う。

## Loop

- 編集ツール / MCP / 取得ツールは無効化されることがある。同じ tool + input の再試行は1回だけで、2回連続失敗なら別ルートへ（例: `create` → terminal で生成、Playwright MCP → Python + CDP、`read_powershell` → ログ出力して `view`）。ただし差分承認が必要な編集は terminal で代替せず、止めて報告する。
- 入力や操作方式を変えても同じ永続 state が2回続いたら fallback ladder 全体を停止し、最終 state・試行済み経路・再開条件を残す。3つ目の迂回策は探さない。
- 反復が増える作業は手順の固定か小さな script にする。
- 非自明な作業は実際の利用経路と応答 schema から合格条件を先に決める。設定値・自己申告・別経路の成功だけで完了とせず、存在未確認の項目や未実行の任意 probe を必須判定にしない。根拠が未取得なら未確認とする。

## Delegate

- 広い検索、長いログ、複数ページ調査、返却が概ね100行を超えそうな read-only 作業は、観点ごとの isolated subagent に委譲する。context isolation は会話履歴の分離であり、tool / file / network の security boundary ではない。
- read-only の探索専用 agent は MCP と `tool_search_tool` を持たないことがあり、`web_fetch` だけだと静かに直 fetch へ劣化する。外部仕様の確認を含むレーンに使わない。
- 子には subgoal・入力・制約・判定基準だけ渡し、返却は decision / key evidence / next action と raw 保存先の相対 path に限る。
- 別チャット / 別エージェントへの引き継ぎは受け手の file 読取能力を確認し、読めれば実在確認済みの絶対 path を、読めなければ添付すべきファイルを示す。自分で添付できないなら添付済みと言わない。再利用・公開資産に絶対 path を残さない。
- review / critic には成果物に加え、判断根拠の原本（データのテキスト化、ダンプ、元仕様）も artifact として渡す。read-only agent は terminal がないので、暗号化・COM・外部コマンド依存の対象は先にテキスト化する。
- 引用一致・件数・存在確認のように決定論的に判定できる項目は script で verify し、subagent には意味論と設計の妥当性を任せる。
- read-only agent の書き込み監査で text を fingerprint する場合、保存・formatter 完了後の raw hash と改行正規化 hash を記録し、正規化 hash も変わる説明できない変更だけを汚染とする。
- `task` は model 省略で親のモデルを継承する場合がある。critic は別ファミリ、簡単な検索・一覧化・要約はユーザーや workflow の指定がなければ利用可能な低コストモデルを明示指定する。高性能モデル・広い tool 権限は設計・難所・最終確認に寄せる。
- 利用可能モデル名は `%APPDATA%\Code\logs\<日時>\agenthost.log` の `Found N models:` 行で確認する。Agent Host の `task` は存在しない名前でも通る場合があるので、probe で一覧を得ようとしない（2026-10-18 実測）。
- モデルを選ぶ・指定するとき（subagent、`.agent.md` の `model`、scheduler task、instruction）は記憶や agent の既定で決めず、上記ログなどの一覧から同ファミリ・tier の最新世代を選ぶ。旧世代はユーザー指定か新世代が使えない場合だけ。instruction / skill 本文はファミリと tier で書き世代・版を固定しない。既存の旧世代固定は更新候補として挙げる（無断で差し替えない）。
- サブエージェントが `thinking` / `redacted_thinking` の 400 や model not found で落ちた場合は、サブエージェント不可と断定せず、一覧の exact name か別モデル経路で1回だけ再試行する。
- 独立タスクは分け、BLOCKED は原因か条件を変えてから再実行する。作業途中で切り出した成果物は未レビューなので別途 gate にかける。
- 表示画像は1リクエスト累計20枚超で失敗する（2026-10-16実測）。10枚を超えそうなら DOM・寸法・hash で判定できる項目は画像を見ず、残りは観点ごとに10枚以内で画像対応モデルの子に渡し、1枚ずつ見てテキストで返させる。メインは要点の数枚だけ。3-5枚はメインで並列に直接見てよい。**ファイル書き出し**を伴う audit は子に一括委任しない。

## Report

- 結論を先に短く返す。成功は成果物と検証結果を中心に、失敗は操作・状態・キーエラー・次の一手を示す。
- context を厚く積んだ session では長い最終報告をチャットに直接書かず file へ書き出し、チャットは実在確認済みの絶対パスと短い要約にする。