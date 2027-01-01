# 用 Homebrew 安裝 Spyglass

[English](README.md) | [한국어](README_ko.md) | [日本語](README_ja.md) | [简体中文](README_zh.md) | **繁體中文**

**[Spyglass](https://github.com/gmoon92/claude-spyglass/blob/main/README_zh-TW.md) 是一款 Mac App，讓你看到交給 Claude Code 的工作進行得如何。** 透過這個儲存庫，可以用 [Homebrew](https://brew.sh) 安裝和更新它。

## 安裝 App

需要一台 Mac、[Claude Code](https://code.claude.com/docs) 和 [Homebrew](https://brew.sh)。

1. 把下面幾行貼到終端機。第二行用來允許 Homebrew 安裝這個儲存庫中的 App，只需執行一次。
   ```bash
   brew tap gmoon92/spyglass
   brew trust gmoon92/spyglass
   brew install --cask gmoon92/spyglass/spyglass-app
   ```
   如果顯示 `trust` 是未知的指令，請先執行 `brew update`，再重新貼上。
2. 從「應用程式」檔案夾打開 **Claude Spyglass**。
3. 把 App 連接到 Claude Code。可以在設定（⌘,）的「連接」中操作。App 會先顯示設定檔裡有哪些地方會變更，在你套用之前，設定檔不會有任何變更。
4. 開一個新的終端機視窗，向 Claude Code 提出請求。這個請求就會顯示在 App 裡。

## 更新 App

1. 把下面兩行貼到終端機。
   ```bash
   brew update
   brew upgrade --cask gmoon92/spyglass/spyglass-app
   ```
2. 結束 App（⌘Q），再重新打開。如果只關閉視窗，舊版本會繼續執行。

記錄和設定都會保留。

## 只安裝伺服器

App 裡已經包含記錄 Claude Code 操作的伺服器，大多數人不需要另外安裝。如果你希望伺服器在登入 Mac 時自動啟動，即使不打開 App 也能繼續記錄，就另外安裝伺服器。你可以在 App 裡連接 Claude Code、查看記錄。如果沒有安裝 App，只要伺服器正在執行，也可以用瀏覽器前往 `http://127.0.0.1:45277` 來連接 Claude Code、查看記錄。

```bash
brew tap gmoon92/spyglass
brew trust gmoon92/spyglass
brew install gmoon92/spyglass/spyglass
brew services start spyglass     # 立即啟動，之後每次登入時也會啟動
```

如果只想在需要時啟動，請用 `spyglass start` 和 `spyglass stop` 代替最後一行。

兩個都安裝時，App 會使用已經在執行的伺服器。伺服器需要另外更新。

```bash
brew update
brew upgrade gmoon92/spyglass/spyglass
brew services restart spyglass   # 如果是用 spyglass start 啟動的，請改用 spyglass restart
```

## 解除安裝

1. 在設定（⌘,）的「連接」中取消連接。刪除 App 和伺服器之後就無法操作了，所以請最先做。
2. 結束 App（⌘Q），把下面這行貼到終端機。
   ```bash
   brew uninstall --cask spyglass-app
   ```
3. 如果另外安裝過伺服器，也一起解除安裝。
   ```bash
   brew services stop spyglass
   brew uninstall spyglass
   ```
4. 記錄仍然儲存在這台 Mac 的 `~/.spyglass/` 裡。如果還想刪除記錄，再執行下面這行。刪除後無法復原。
   ```bash
   rm -rf ~/.spyglass
   ```

## 這款 App 未經 Apple 公證

Spyglass 是免費 App，沒有用付費的 Apple 開發者帳號簽署，所以沒有經過 Apple 的檢查（公證）。第一次打開這類 App 時，macOS 會阻擋。用 Homebrew 安裝時，這個儲存庫裡的安裝檔會只為這一款 App 解除阻擋。具體做了什麼，可以直接查看 [Casks/spyglass-app.rb](Casks/spyglass-app.rb)。

## 了解更多

- [Spyglass 介紹](https://github.com/gmoon92/claude-spyglass/blob/main/README_zh-TW.md)
- [各版本的更新內容](https://github.com/gmoon92/claude-spyglass/releases)
- [回報問題](https://github.com/gmoon92/claude-spyglass/issues)
