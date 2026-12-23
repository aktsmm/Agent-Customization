---
description: "PowerShell ターミナル操作規約（PowerShell 互換、破壊的操作の注意、task と terminal の使い分け）"
applyTo: "**"
---


<!-- syncToGlobal: true -->
<!-- author: aktsmm -->
<!-- repository: https://github.com/aktsmm/Agent-Customization -->
<!-- license: CC BY-NC-SA 4.0 -->
<!-- copyright: Copyright (c) 2025 aktsmm -->
<!-- updated: 2026-12-17 -->

# PowerShell Terminal Instructions

## 1. 実行前チェック

- 最初に `Get-Location` で現在地を確認する。
- 想定ディレクトリと違う場合は `Set-Location` で移動し、複数リポジトリ環境では対象 repo であることを確認する。
- ファイル操作・script / CLI 実行前は `Test-Path` などで対象の存在を確認する。script / 実行ファイルが不在なら実行せず、read/grep などの代替検証へ切り替える。

## 2. PowerShell 構文を使う

- Bash 構文を混ぜず、連結は `;`、出力破棄は `$null`（`&&`、`/dev/null` 不可）。heredoc (`<<EOF` / `<<'PATCH'`) や patch 本文を terminal に送らず、編集ツールか短い単発コマンドを使う。
- native command の検証は単発または各実行直後に `$LASTEXITCODE` を確認する。後続の成功で失敗が隠れ、`| Select-Object -First/-Last` で成功でも 1 になることがある。終了コード判定時は出力を変数に受けた直後に読む。
- `foreach (...) { ... }` 直後の pipe は `An empty pipe element is not allowed` になる。変数経由か `ForEach-Object` を使う。
- `pwsh -File script.ps1 -Names a,b` は1文字列。配列は `pwsh -NoProfile -Command "& '<script>' -Names @('a','b')"` で渡す。
- Python の複数行、または1行でも regex（`(?<!...)` 等）・f-string の `{}`・`|` を含むコードは `-c` に渡さず、編集ツールで一時スクリプトを作成し実行後に削除する。
- 変数名は大文字小文字を区別しない。parameter とローカル変数には別名を使う。

## 3. 安全運用

- 削除や移動などの破壊的操作は、対象パスを明示して実行する。
- `Stop-Process` はコマンドポリシー上 `-Id $var`（変数式）が拒否され数値リテラル（`-Id 12345`）のみ通る。先に `Get-NetTCPConnection` 等で対象プロセスの数値 PID を出力・確認し、次の実行で該当 PID をリテラル指定して停止する。
- 並行 writer がいる場所のファイル退避は copy→検証→削除にせず、同一ボリューム内の rename で移す（検証後〜削除前の更新を失わない）。移動後に hash と元位置への再作成を確認する。
- ワイルドカード削除は最小限にし、一時ファイルは明示名で削除する。repo ルートや `tmp/` の glob は tracked file や他作業のファイル・フォルダを巻き込む。
- ブラウザの user data / profile directory を削除する前に、それが既定プロファイルか、一時 `--user-data-dir` かを確認する。既定プロファイル削除は通常禁止し、一時プロファイルだけを対象にする。
- CDP で既存ブラウザを再利用する前に、debug port と親プロセスを確認する。debug port なしの既存プロセスに `--remote-debugging-port` を追加しても、起動は既存プロセスに合流し port が開かないことがある。
- 既存ブラウザの終了が必要な CDP 復旧は明示承認なしに行わず、port を開けない場合は同じ起動を反復せず、失敗理由と再開条件を記録する。
- `git reset --hard` など不可逆操作の前に、変更確定またはバックアップを行う。

## 4. 長時間プロセス

- サーバー・watch・監視処理はバックグラウンド実行を優先する。
- 長時間実行時は、ユーザーへ意図と停止方法を簡潔に伝える。
- 数十分以上かかる本体処理を chat terminal で起動しない。chat terminal は会話の進行で回収され、プロセスツリーごと落ちる。既存の適切な task など session 外の起動口を優先し、進捗は artifact（ログ、summary JSON、プロセス生存）から取得する。
- 無人実行（Scheduler 等）の prompt では、数秒以上無出力になるコマンドの stdout で分岐させない。sync 実行は無出力のまま先に返るため、結果ファイルを書かせ、記録時刻が今回の実行開始後であることを確認して読む。

## 4.5 Task vs Terminal

- 単発調査・検証、デバッグ、認証・環境変数依存、出力追跡・復旧は terminal 優先。同じ terminal は直列化し、実行環境の独立を確認できた場合だけ並列化する。同じ単発実行が2回以上なら script / CLI 化を検討する。
- task は再利用する stable entry point、watch、background job、problem matcher が必要な場合に限る。既存の generic process task / input 付き task を優先。既存でも input 値・承認を確認し、無人で対話入力・承認が必要なら停止する。
- 新規 task は再利用入口の整備、本人の明示依頼、安全契約で必要な場合に限る。作成ツールは手動承認前提。無人の承認不要な復旧には使わず、別ツールで承認を回避しない。
- `retry` `debug` `with fresh auth`、日付入り・対象固定など単発派生 task は常設しない。完了前に自作の一時 task・スクリプトだけ削除する。
- 起動前に label でなく `command` / `args`・所有対象を確認する。対象未限定の queue / runner は他セッションの作業も消費するとみなし、対象限定 task の代わりに使わない。他セッションの作業は実行・削除しない。
- `.vscode/tasks.json` の `command` や `args` にはローカル絶対パスを直書きせず、ワークスペース配下は `${workspaceFolder}` を使う。例外は task `label` か近傍コメントで理由を残す。

## 5. 運用メモ

- 一時変数を使うコマンド（例: `gh issue comment --body`）は、変数定義と実行を同一ターミナル実行にまとめる。
- `gh` 等の空白を含む検索式と `--json a,b,c` は、分解を防ぐため1つの文字列として引用する。`--jq` はシングルクォートで囲み、`$j` 等の変数をPowerShellに展開させない。
- `{}` を含む引数はPowerShellの解釈を防ぐためシングルクォートで囲む。Git の reflog / upstream も対象（例: `git rev-list --left-right --count 'HEAD...@{upstream}'`）。
- PowerShell の二重引用符内で `\"` はエスケープにならず文字列が途中で切れ（`>>` 継続待ちで止まる）、`` ` `` はエスケープ文字として消費される。リテラルな `"` や `` ` `` を含む regex や `rg` への引数は単一引用符で囲む。また `dir/*.py` はネイティブコマンドへ展開されず `rg` が os error 123 で落ちるため、`rg <pattern> dir -g '*.py'` を使う。
- 日本語を含むファイルや JSON を扱うときは UTF-8 を維持する。terminal 表示が化けるときは、`$env:PYTHONUTF8='1'` を設定し、`cmd /c "... > file"` で UTF-8 のままファイルへ出して `view` や `Get-Content -Encoding UTF8` で読む。
- `.ps1` は既定で BOM なし UTF-8 で保存し、日本語を含む場合は ANSI 解釈する Windows PowerShell 5.1 ではなく `pwsh` で実行する（`powershell.exe` のインライン文字列に日本語リテラルを渡すと CP932 2バイト目 `0x5C` で引用符・括弧の構文破損が起きるため、日本語 regex は UTF-8 ファイルまたは `\uXXXX` で渡す）。対応する task の `command` も `pwsh` にし、構文は `[System.Management.Automation.Language.Parser]::ParseFile()` で検証する。ただし配布先等で Windows PowerShell 5.1（`powershell.exe`）互換が要件の資産に限り、`.ps1` / `.psm1` を UTF-8 with BOM で保存し、PS 7 環境から `powershell.exe` を子プロセス起動する際は親の PS 7 用 `PSModulePath` を除外して標準モジュール解決の破損を防ぎ、モジュール導入先も PS 5.1 と PS 7 で別管理として扱う。
- `Write-Host` 主体のscriptの証跡は通常のpipelineではなく全ストリームリダイレクト `*> path.txt` で保存し、生成ファイルのバイト数を確認する。複数行ブロック実行後の表示が欠けた場合も、再実行前に単独のreadで実際の書き込み結果を確認する。
- `Get-Content -Raw` は CRLF を保持する。multiline regex で行末を照合するときは改行前の `\r` を許容するか、`\r?\n` で split する。
- スクリプトや CLI の変更系操作は、既定を read-only / dry-run にし、破壊的変更や外部反映は `--apply` などの明示フラグを必須にする。
- 不要な async / timeout terminal は作業完了前に閉じ、共有 terminal は不要と断定できる場合だけ対象にする。残す場合は理由と停止方法を報告する。
- 中断された tool 呼び出しのプロセスは裏で動き続けることがある。再実行や同名の一時ファイル・一時 index の作成前に、実行中プロセスを確認する。一時ファイル名は固定せず GUID 付きにし、他の実行に消される前提で使う。
- 二重引用符内の `$name:` は scope 付き変数として解釈され構文エラーになる。`${name}:` と書く。`Start-Process` に `#fragment` 付きの `file://` URI を直接渡すとフラグメントまでファイル名扱いされ失敗するため、`Start-Process 'msedge.exe' -ArgumentList $uri` のようにブラウザー実行ファイルへ引数渡しする。`git cat-file --batch-check` のようなプロセスへ同期的に入出力するときは、約4KB のパイプ上限で詰まるため 30 件程度ずつ書いて読む。数千件の path を渡す git は、コマンド行ではなく `--pathspec-from-file` と `--pathspec-file-nul` を使う。
- 低頻度の shell 復旧、credential、publish、CDP、Office ロックは、該当時に `$HOME\.copilot\references\terminal-operations-notes.instructions.md` を読む。