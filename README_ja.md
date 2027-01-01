# Homebrew でインストールする Spyglass

[English](README.md) | [한국어](README_ko.md) | **日本語** | [简体中文](README_zh.md) | [繁體中文](README_zh-TW.md)

**[Spyglass](https://github.com/gmoon92/claude-spyglass/blob/main/README_ja.md) は、Claude Code に任せた作業がどう進んだのかを見せてくれる Mac アプリです。** このリポジトリを使うと、[Homebrew](https://brew.sh) でアプリのインストールとアップデートができます。

## アプリのインストール

Mac、[Claude Code](https://code.claude.com/docs)、[Homebrew](https://brew.sh) が必要です。

1. ターミナルに貼り付けます。2行目は、Homebrew がこのリポジトリのアプリをインストールすることを許可するコマンドで、最初の一度だけ必要です。
   ```bash
   brew tap gmoon92/spyglass
   brew trust gmoon92/spyglass
   brew install --cask gmoon92/spyglass/spyglass-app
   ```
   `trust` が不明なコマンドだと表示されたら、`brew update` を実行してから、もう一度貼り付けてください。
2. アプリケーションフォルダから **Claude Spyglass** を開きます。
3. アプリを Claude Code に接続します。設定（⌘,）の「接続」から行えます。設定ファイルのどこが変わるのかを先に表示し、適用するまでファイルは変更されません。
4. ターミナルを新しく開いて、Claude Code にリクエストを送ります。そのリクエストがアプリに表示されます。

## アプリのアップデート

1. ターミナルに貼り付けます。
   ```bash
   brew update
   brew upgrade --cask gmoon92/spyglass/spyglass-app
   ```
2. アプリを終了（⌘Q）して、もう一度開きます。ウインドウを閉じただけでは、前のバージョンが動き続けます。

記録と設定はそのまま残ります。

## サーバーだけをインストール

アプリには Claude Code での作業を記録するサーバーが含まれているため、ほとんどの方はサーバーを別にインストールする必要はありません。Mac へのログイン時にサーバーが自動で起動し、アプリを開かなくても記録が続くようにしたい場合は、サーバーを別にインストールしてください。Claude Code との接続や記録の確認は、アプリでできます。アプリがなくても、サーバーが動いていれば、ブラウザで `http://127.0.0.1:45277` を開いて接続や記録の確認ができます。

```bash
brew tap gmoon92/spyglass
brew trust gmoon92/spyglass
brew install gmoon92/spyglass/spyglass
brew services start spyglass     # 今すぐ起動し、ログインのたびに起動する
```

必要なときだけ起動するには、最後の行の代わりに `spyglass start` と `spyglass stop` を使います。

両方をインストールした場合、アプリはすでに動いているサーバーを使います。サーバーは別にアップデートします。

```bash
brew update
brew upgrade gmoon92/spyglass/spyglass
brew services restart spyglass   # spyglass start で起動した場合は、代わりに spyglass restart を使う
```

## アンインストール

1. 設定（⌘,）の「接続」で、接続を元に戻します。アプリとサーバーを削除したあとではできないので、最初に行ってください。
2. アプリを終了（⌘Q）して、ターミナルに貼り付けます。
   ```bash
   brew uninstall --cask spyglass-app
   ```
3. サーバーを別にインストールした場合は、サーバーも削除します。
   ```bash
   brew services stop spyglass
   brew uninstall spyglass
   ```
4. 記録はこの Mac の `~/.spyglass/` に残ります。記録も消すときは、次の行も実行します。消した記録は元に戻せません。
   ```bash
   rm -rf ~/.spyglass
   ```

## Apple の公証を受けていないアプリです

Spyglass は無料のアプリで、有料の Apple 開発者アカウントによる署名をしていないため、Apple の確認（公証）を受けていません。こうしたアプリは、初めて開くときに macOS がブロックします。Homebrew でインストールすると、このリポジトリのインストール用ファイルが、このアプリに限ってブロックを解除します。何をしているのかは [Casks/spyglass-app.rb](Casks/spyglass-app.rb) でそのまま確認できます。

## もっと詳しく

- [Spyglass の紹介](https://github.com/gmoon92/claude-spyglass/blob/main/README_ja.md)
- [バージョンごとの変更点](https://github.com/gmoon92/claude-spyglass/releases)
- [問題を報告する](https://github.com/gmoon92/claude-spyglass/issues)
