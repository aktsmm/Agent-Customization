---
description: "Microsoft Graph の委任認証、Azure CLI / Connect-MgGraph、AADSTS65002、管理者承認、Conditional Access、device code、scope 確認を扱うときに使う"
---

<!-- syncToGlobal: true -->
<!-- author: aktsmm -->
<!-- repository: https://github.com/aktsmm/Agent-Customization -->
<!-- license: CC BY-NC-SA 4.0 -->
<!-- copyright: Copyright (c) 2025 aktsmm -->
<!-- updated: 2026-12-17 -->

# Microsoft Graph Delegated Authentication

Microsoft Graph の委任認証と consent failure の切り分けに使う。Graph API の機能仕様やメール運用ルールは扱わない。

## Authentication

- device code flow は既定で使わない。通常の browser interactive flow を使い、Conditional Access が拒否したら別の device code 経路へ切り替えず停止する。
- 必要な delegated scope だけを要求する。失敗時に `Mail.Send`、application permission、より強い scope へ切り替えない。
- 公式 Docs 上「管理者同意不要」とされる delegated scope（`Files.ReadWrite.All` 等）でも、テナントの user consent 設定次第で非管理者は「管理者の承認が必要」で止まるため、実環境確認なしに同意不要と断定しない。
- Windows で別アカウントの誤選択や WAM が統合ターミナルの裏に隠れるのを避けるには `Set-MgGraphOption -DisableLoginByWAM $true` を使う（デバイス準拠 CA が WAM を要求する場合を除く）。アカウントや scope の切替前は `Disconnect-MgGraph` を実行する。
- 工程別の委任アカウントは UPN だけを環境変数か Git 除外 `.env` で受け取る。秘密値は持たせない。`Get-MgContext` で対象 UPN・tenant が一致し、必要 scope をすべて含み、指定された権限上限も守れる場合だけ接続を再利用する。不一致・不足・UPN 未指定なら切断し、`Connect-MgGraph -LoginHint` で対象を選択させる。
- Azure CLI の subscription / tenant login と、対象 Graph scope への consent は別状態として確認する。テナント切り替え成功だけで Graph 権限取得済みと判断しない。

## Failure Routing

- `az login --scope https://graph.microsoft.com/<scope>` の `AADSTS65002` は Azure CLI の first-party client と Graph 間の preauthorization 不足。tenant 切替・再ログインで繰り返さず、その client 経路を止める。
- `Connect-MgGraph -Scopes <scope>` のブラウザ対話で管理者承認を求められたら tenant consent policy の制約として停止。app 名・delegated scope・対象 tenant・承認が必要な旨だけ報告する。
- 管理者承認が得られなくても application permission・別 app・UI automation 等へ暗黙に迂回しない。

## Token Safety And Verification

- access token の値や token CLI の生出力を表示・保存しない。
- `Get-MgContext` の account、tenant、scopes、またはメモリ内で decode した JWT の `tid` / `scp` だけを確認する。
- 接続直後・再接続後を含め操作前に account・tenant が対象と一致し、必要 scope をすべて含むことを確認する。権限上限が重要なら不要な scope がないことも確認する。不一致・不足・確認不能のまま操作しない。
- 複数行の確認スニペットでは `if (Get-MgContext)` で接続成立を確認し、`Invoke-MgGraphRequest` には `-SkipHttpErrorCheck` を付けて未接続時のステータス `0` 表示や 403 例外中断を防ぐ。
- 認証が完了していなければ、Graph API の変更要求を実行済みと報告しない。