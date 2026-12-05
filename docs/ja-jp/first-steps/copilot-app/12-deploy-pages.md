---
title: "レッスン 12 - GitHub Pages でサイトを公開する"
description: "GitHub Copilot app を使用して Pages ワークフローを設定し、Pull Request を確認して公開された Space Quiz を検証します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使用して、Space Quiz を一般公開します。Copilot はワークフローの準備とデプロイを支援できますが、変更の確認とサイトが公開されていることの確認は学習者が行います。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages のデプロイ設定を依頼する。
- マージ前にワークフローと Pull Request を確認する。
- デプロイの進行状況を確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が試すための公開方法が必要です。GitHub Pages に公開すると、サーバーやランタイムの依存関係を追加せずに、公開 URL から利用できます。
