---
root: false
targets:
  - "*"
globs:
  - "src/**/*.tsx"
  - "src/**/*.css"
  - "postcss.config.mjs"
  - "tailwind.config.*"
description: Tailwind CSSを使ったスタイリングの決まりごと
---

# スタイリング

- Tailwind CSSの一貫したパターンを使用する
  - `flex`と`flex-col`でFlexboxレイアウト
  - `gap-2`で要素間のスペーシング
  - `items-center`で垂直方向の中央揃え
- 入力フィールド、セレクト、ボタンのクラスは、`src/components/translation/`にある既存の要素とそろえる
- `tailwind.config.ts`は不要（Tailwind CSS v4ではオプション）
- カスタムテーマは`src/app/globals.css`内の`:root`または`@theme`で定義する
