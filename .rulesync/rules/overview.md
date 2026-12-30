---
root: true
targets:
  - "*"
globs:
  - "**/*"
description: このリポジトリで作業するAIエージェント向けのガイド
---

# このリポジトリで作業するためのガイド

This file provides guidance to AI agents when working with code in this repository.

`CLAUDE.md`、`.claude/rules/`、`.github/copilot-instructions.md`、`.github/instructions/`はrulesyncで生成しています。
直接編集せず、`.rulesync/rules/`を編集してから`bunx rulesync generate`を実行してください。

## 脆弱性の報告

- レビューで脆弱性を見つけた場合は、公開のIssueやPRに詳細を書かず、まず依頼者に報告する
