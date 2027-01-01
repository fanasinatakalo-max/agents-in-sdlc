---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、プルリクエスト自動化を学びながら、Tailspin Toys の変更を 2 件作成、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot CLI][about-copilot-cli]** は、ターミナルで GitHub Copilot をエージェント型コーディング アシスタントとして利用できるようにします。コマンド ラインからコードベースを調査し、コードを生成し、コマンドを実行し、外部ツールに接続できるため、グラフィカル エディターに切り替えずに作業できます。

ワークショップは、次の 1 つの継続的な Tailspin Toys ワークフローに沿って進めます。

1. GitHub Codespacesでプロジェクトを準備し、Copilot CLI をインストールして操作を確認します。
2. 星評価の変更を行い、ブラウザーで確認して、最初のプルリクエストを手動でマージします。
3.フィルタリング Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで実装して、Interactive モードでレビューします。
4.リポジトリの指示を更新し、フィルタリング作業に適用します。
5.既存の `quality-checks` スキルをカスタマイズし、プロジェクト チェックに使用します。
6.Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングを確認します。
7.品質保証 (QA) カスタムエージェントを作成し、要件、カバレッジ、検証証跡のレビューに使用します。
8.フィルタリングの完全な変更をレビューし、Agent Merge を使用してプルリクエストを作成およびマージします。
9.コンテキスト、モデル、共有、クラウドへの任意の委任に便利なスラッシュ コマンドを確認します。

ワークショップは、星評価とフィルタリングという 2 件のプルリクエストに集中します。フィルタリングと品質のワークフローは、指示の更新、スキルの更新、QA プロファイル、テストを共有するため、会話とブランチを引き継いで作業します。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストール、認証し、操作を確認します |
| [2. 星評価を追加する: 簡単な変更][ex2] | 最初の変更 | 既存の評価と null の代替表示を表示し、最初のプルリクエストをマージします |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilotで構築し、Interactive モードでレビューします |
| [4. カスタム指示で Copilot をガイドする][ex4] | コンテキスト | 指示を確認、更新し、フィルタリングに適用します |
| [5. quality-checks スキルをカスタマイズして使用する][ex5] | 繰り返し可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザー観測 | CLI に MCP を設定し、ブラウザーでフィルタリングの動作を確認します |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、最終的な検証証跡を収集します |
| [8. 機能のプルリクエストを作成してマージする][ex8] | レビューとマージ | 完全な変更をレビューし、プルリクエストを作成して Agent Merge を使用します |
| [9. GitHub Copilot CLI のスラッシュ コマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、クラウド エージェントへの任意の委任を確認します |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認します |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づくエージェントをデプロイして、Web サイトに接続します |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
