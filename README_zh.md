# 用 Homebrew 安装 Spyglass

[English](README.md) | [한국어](README_ko.md) | [日本語](README_ja.md) | **简体中文** | [繁體中文](README_zh-TW.md)

**[Spyglass](https://github.com/gmoon92/claude-spyglass/blob/main/README_zh.md) 是一款 Mac 应用，让你看到交给 Claude Code 的工作进行得怎么样。** 通过这个仓库，可以用 [Homebrew](https://brew.sh) 安装和更新它。

## 安装应用

需要一台 Mac、[Claude Code](https://code.claude.com/docs) 和 [Homebrew](https://brew.sh)。

1. 把下面几行粘贴到终端。第二行用来允许 Homebrew 安装这个仓库中的应用，只需执行一次。
   ```bash
   brew tap gmoon92/spyglass
   brew trust gmoon92/spyglass
   brew install --cask gmoon92/spyglass/spyglass-app
   ```
   如果提示 `trust` 是未知命令，请先执行 `brew update`，再重新粘贴。
2. 从“应用程序”文件夹打开 **Claude Spyglass**。
3. 把应用连接到 Claude Code。可以在设置（⌘,）的“连接”中操作。应用会先告诉你设置文件里有哪些地方要改，在你点击“应用”之前，设置文件不会有任何改动。
4. 新开一个终端，向 Claude Code 提出请求。这个请求就会显示在应用里。

## 更新应用

1. 把下面两行粘贴到终端。
   ```bash
   brew update
   brew upgrade --cask gmoon92/spyglass/spyglass-app
   ```
2. 退出应用（⌘Q），再重新打开。如果只关闭窗口，旧版本会继续运行。

记录和设置都会保留。

## 只安装服务器

应用里已经包含记录 Claude Code 操作的服务器，大多数人不需要另外安装。如果你希望服务器在登录 Mac 时自动启动，即使不打开应用也能继续记录，就单独安装服务器。你可以在应用里连接 Claude Code、查看记录。如果没有安装应用，只要服务器正在运行，也可以用浏览器访问 `http://127.0.0.1:45277` 来连接 Claude Code、查看记录。

```bash
brew tap gmoon92/spyglass
brew trust gmoon92/spyglass
brew install gmoon92/spyglass/spyglass
brew services start spyglass     # 立即启动，以后每次登录时也会启动
```

如果只想在需要时启动，请用 `spyglass start` 和 `spyglass stop` 代替最后一行。

两个都安装时，应用会使用已经在运行的服务器。服务器需要单独更新。

```bash
brew update
brew upgrade gmoon92/spyglass/spyglass
brew services restart spyglass   # 如果是用 spyglass start 启动的，请改用 spyglass restart
```

## 卸载

1. 在设置（⌘,）的“连接”中撤销连接。删除应用和服务器之后就无法操作了，所以请最先做。
2. 退出应用（⌘Q），把下面这行粘贴到终端。
   ```bash
   brew uninstall --cask spyglass-app
   ```
3. 如果单独安装过服务器，也一起卸载。
   ```bash
   brew services stop spyglass
   brew uninstall spyglass
   ```
4. 记录仍然保存在这台 Mac 的 `~/.spyglass/` 里。如果还想删除记录，再执行下面这行。删除后无法恢复。
   ```bash
   rm -rf ~/.spyglass
   ```

## 这款应用没有经过 Apple 公证

Spyglass 是免费应用，没有用付费的 Apple 开发者账户签名，所以没有经过 Apple 的检查（公证）。第一次打开这类应用时，macOS 会阻止。用 Homebrew 安装时，这个仓库里的安装文件会只为这一款应用解除阻止。具体做了什么，可以直接查看 [Casks/spyglass-app.rb](Casks/spyglass-app.rb)。

## 了解更多

- [Spyglass 介绍](https://github.com/gmoon92/claude-spyglass/blob/main/README_zh.md)
- [各版本的更新内容](https://github.com/gmoon92/claude-spyglass/releases)
- [反馈问题](https://github.com/gmoon92/claude-spyglass/issues)
