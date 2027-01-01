---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot クラウド エージェントの演習を開始する前に、必要な環境を準備します。Tailspin Toys リポジトリのコピーを作成し、指示ファイルの編集とクラウド エージェントの作業レビューに使用できる [Codespace][codespaces]を起動します。

## ラボ リポジトリをセットアップする

作成するコード用のリポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める際に使用します。

1. 新しいブラウザー ウィンドウで、[Tailspin Toys テンプレート][tailspin-template]に移動します。
2. ラボ リポジトリ ページで **このテンプレートを使用** ボタンを選択し、自分用のリポジトリのコピーを作成します。続いて **新しいリポジトリを作成** を選択します。

    ![このテンプレートを使用ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主導するイベントの一環としてワークショップを受講している場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilot を利用できる組織内に新しいリポジトリを作成します。

    ![リポジトリ テンプレート設定の入力](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）をメモします。このラボの後半で参照します。

## Codespace を作成する

次に、Codespace を使用してラボの演習を完了します。

[GitHub Codespaces][codespaces] は、ブラウザーからコードの作成、実行、デバッグができるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な IDE を提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい Codespace を作成](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、すべてのサービスを手動でインストールするよりもはるかに高速です。この間、次に取り組む GitHub Copilot のその他の機能を確認できます。

> [!CAUTION]
> 後の演習で Codespace に戻ります。今のところ、ブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] 内で実行できるように構築されています。どちらもスムーズな体験に必要な前提条件がインストールされています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択します。VS Code が Codespace と同じ dev container を構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボ リポジトリのコピーを作成できました。また、Copilot クラウド エージェントと並行して作業するために使用する Codespace の作成も開始しました。

## 次のステップ

クラウド エージェントが従うカスタム指示を追加しましょう。[演習 1 - カスタム指示][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
