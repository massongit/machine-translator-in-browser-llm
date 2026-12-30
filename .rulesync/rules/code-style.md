---
root: false
targets:
  - "*"
globs:
  - "src/**/*"
  - "eslint.config.mjs"
description: コードの決まりごと
---

# コードの決まりごと

## ブラウザAPI

- `LanguageDetector`と`Translator`はブラウザ専用で、Next.jsのSSR環境には存在しない
- ブラウザAPIを使用するコンポーネントは、`dynamic` importで`ssr: false`を指定してクライアント側でのみレンダリングする
- APIの存在チェックは`useEffect`内で実行する

## React

- すべてのhooks（`useState`、`useEffect`）は条件分岐より前に配置する
- `useEffect`内での同期的な`setState`呼び出しを避ける
- 派生状態（他の状態から計算できる値）は、状態ではなく計算値として定義する

## その他

- インポートは`@/`エイリアスを使用する（`./src/`にマッピング）
- UIテキストはすべて日本語にする
- ESLintの`n/no-missing-import`は無効化している（Next.jsのパスエイリアスをサポートするため）

## セキュリティ

- 入力文、推定された言語、翻訳結果はJSXの`{}`で文字列として表示する。`dangerouslySetInnerHTML`や`innerHTML`、`eval`は使わない
- 翻訳はブラウザ内で完結させる。入力文や翻訳結果を外部に送信したり、ログに出力したりしない
