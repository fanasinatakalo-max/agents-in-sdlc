---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使用して Pages ワークフローを設定し、プルリクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使用してデプロイし、Space Quiz の公開先を提供します。Copilot はワークフローの準備とデプロイの案内を行いますが、変更をレビューし、サイトが公開されていることを確認する責任はユーザーにあります。

このレッスンでは、次を行います。

- Copilot に GitHub Pages デプロイの設定を依頼します。
- マージ前にワークフローとプルリクエストをレビューします。
- デプロイを追跡し、公開されたサイトを確認します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、他のユーザーが簡単に利用できる公開方法が必要です。単一ファイルのサイトを GitHub Pages で公開すると、サーバーやランタイム依存関係を追加せずにパブリック URL で利用できます。

## Copilot にデプロイの準備を依頼する

> [!WARNING]
> プルリクエストの作成ではコードをコミットおよびプッシュする場合があります。プロンプトを送信する前に、承認設定と宛先リポジトリを確認してください。**Approve all** を使用すると、別の確認プロンプトが表示されない可能性があります。

Copilot app の `space-quiz` セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. リポジトリに README がまだ存在しない場合にのみ追加されることを確認します。
2. ワークフローのビルドおよびデプロイ手順、トリガー、権限など、プルリクエストの変更をレビューします。
3. ワークフローが、未マージのプルリクエストではなくデフォルト ブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要なプルリクエスト チェックが通過するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプルリクエストのマージ、リポジトリの Pages 設定の変更、サイトの公開をエージェントに承認します。レビューを完了し、リポジトリとプルリクエストを確認した後にのみ送信してください。承認設定によっては、追加の確認なしでこれらの操作が実行される場合があります。

レビューしたプルリクエストの番号を `<PR_NUMBER>` に置き換えて、次の別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz のプルリクエスト、Build website、Upload artifact、Deploy to Pages の手順を含む GitHub Actions の Deploy website 実行成功、および yourname.github.io/space-quiz/ に公開された Space Quiz を示す 3 段階の図](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで追跡します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効化またはマージできない場合は、エージェントからの具体的な指示に従ってください。デプロイが完了し、公開されたサイトが読み込まれるまでタスクは完了したことにしないでください。

## まとめと次のステップ

Space Quiz をライブサイトとして公開でき、エージェントの報告だけを信頼せずにデプロイを確認しました。[レッスン 13: レビューと次のステップ][next-lesson]に進んでください。

[next-lesson]: ../13-review/
