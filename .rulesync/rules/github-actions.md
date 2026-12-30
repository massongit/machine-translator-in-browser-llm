---
root: false
targets:
  - "*"
globs:
  - ".github/workflows/**/*"
  - "scripts/**/*"
description: GitHub Actionsとスクリプトの決まりごと
---

# GitHub Actionsとスクリプトの決まりごと

書き込み権限のあるトークンを使い、PRのコードやブランチ名を扱うワークフローがあります。

- gitのref名には`` ` ``、`'`、`"`、`$`、`;`なども使える
- シェルでは変数を必ずダブルクォートで囲み、`eval`や文字列からのコマンド組み立てをしない
- 外部から入る値を`GITHUB_ENV`や`GITHUB_OUTPUT`に書き込む場合は、改行で別の値を注入されないよう、ランダムなdelimiterのheredoc形式を使う
- `permissions`は必要最小限にする
- 書き込み権限のあるトークンや秘密情報を、PRのコードや依存パッケージを実行するstepに渡さない
- `pull_request_target`や`workflow_run`では、PRのコードをチェックアウトして実行しない
- 外部のActionsには、バージョンをコメントで併記する
- `.github/workflows/actions.lock`は直接編集せず、`gh actions-lock`で更新する
- npmパッケージやGoモジュールを取得する前に、Takumi Guardのsetup用Actionを実行する
