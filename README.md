# Spyglass for Homebrew

**English** | [한국어](README_ko.md) | [日本語](README_ja.md) | [简体中文](README_zh.md) | [繁體中文](README_zh-TW.md)

**[Spyglass](https://github.com/gmoon92/claude-spyglass) is a Mac app that shows you how the work you gave Claude Code went.** This repository lets you install and update it with [Homebrew](https://brew.sh).

## Install the app

You need a Mac, [Claude Code](https://code.claude.com/docs) and [Homebrew](https://brew.sh).

1. Paste this into Terminal. The second line lets Homebrew install the app from this repository. You only need it once.
   ```bash
   brew tap gmoon92/spyglass
   brew trust gmoon92/spyglass
   brew install --cask gmoon92/spyglass/spyglass-app
   ```
   If Homebrew doesn't recognize `trust`, run `brew update` and paste the lines again.
2. Open **Claude Spyglass** from your Applications folder.
3. Connect the app to Claude Code. You can do this under Connection in Settings (⌘,). The app first shows you what will change in your settings file, and nothing changes until you apply it.
4. Open a new terminal and send Claude Code a request. It shows up in the app.

## Update the app

1. Paste this into Terminal.
   ```bash
   brew update
   brew upgrade --cask gmoon92/spyglass/spyglass-app
   ```
2. Quit the app (⌘Q) and open it again. If you only close the window, the old version keeps running.

Your records and settings stay as they are.

## Install only the server

Most people don't need this, because the app comes with the server. Install the server on its own if you want it to start when you log in and keep recording without opening the app. You still connect Claude Code and look at your records in the app.

```bash
brew tap gmoon92/spyglass
brew trust gmoon92/spyglass
brew install gmoon92/spyglass/spyglass
brew services start spyglass     # start now, and every time you log in
```

To start it only when you need it, use `spyglass start` and `spyglass stop` instead of the last line.

If you have both, the app uses the server that is already running. Update the server separately:

```bash
brew update
brew upgrade gmoon92/spyglass/spyglass
brew services restart spyglass   # if you use spyglass start, run spyglass restart instead
```

## Uninstall

1. Undo the connection under Connection in Settings (⌘,). Do this first, because you need the app to do it.
2. Quit the app (⌘Q) and paste this into Terminal.
   ```bash
   brew uninstall --cask spyglass-app
   ```
3. If you installed the server on its own, remove it too.
   ```bash
   brew services stop spyglass
   brew uninstall spyglass
   ```
4. Your records stay in `~/.spyglass/` on this Mac. To delete them as well, run this line too. Deleted records can't be recovered.
   ```bash
   rm -rf ~/.spyglass
   ```

## The app is not notarized by Apple

Spyglass is free and is not signed with a paid Apple developer account, so Apple has not checked it. macOS normally blocks apps like this the first time you open them. When you install with Homebrew, the install file in this repository removes that block for this app only. You can read exactly what it does in [Casks/spyglass-app.rb](Casks/spyglass-app.rb).

## Learn more

- [About Spyglass](https://github.com/gmoon92/claude-spyglass)
- [What's new in each version](https://github.com/gmoon92/claude-spyglass/releases)
- [Report a problem](https://github.com/gmoon92/claude-spyglass/issues)
