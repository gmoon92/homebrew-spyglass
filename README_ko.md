# Homebrew 로 설치하는 Spyglass

[English](README.md) | **한국어** | [日本語](README_ja.md) | [简体中文](README_zh.md) | [繁體中文](README_zh-TW.md)

**[Spyglass](https://github.com/gmoon92/claude-spyglass/blob/main/README_ko.md) 는 Claude Code 에 맡긴 일이 어떻게 진행됐는지 보여 주는 Mac 앱입니다.** 이 저장소를 쓰면 [Homebrew](https://brew.sh) 로 앱을 설치하고 업데이트할 수 있습니다.

## 앱 설치

Mac, [Claude Code](https://code.claude.com/docs), [Homebrew](https://brew.sh) 가 필요합니다.

1. 터미널에 붙여 넣습니다. 둘째 줄은 Homebrew 가 이 저장소의 앱을 설치하도록 허락하는 명령이고, 처음 한 번만 하면 됩니다.
   ```bash
   brew tap gmoon92/spyglass
   brew trust gmoon92/spyglass
   brew install --cask gmoon92/spyglass/spyglass-app
   ```
   `trust` 를 모르는 명령이라고 나오면 `brew update` 를 실행한 뒤 다시 붙여 넣습니다.
2. 응용 프로그램 폴더에서 **Claude Spyglass** 를 엽니다.
3. 앱을 Claude Code 와 연결합니다. 설정(⌘,)의 「연결」에서 할 수 있습니다. 설정 파일에서 무엇이 바뀌는지 앱이 먼저 보여 주고, 적용하기 전에는 파일이 바뀌지 않습니다.
4. 터미널을 새로 열고 Claude Code 에 요청을 보냅니다. 그 요청이 앱에 나타납니다.

## 앱 업데이트

1. 터미널에 붙여 넣습니다.
   ```bash
   brew update
   brew upgrade --cask gmoon92/spyglass/spyglass-app
   ```
2. 앱을 종료(⌘Q)하고 다시 엽니다. 창만 닫으면 이전 버전이 계속 실행됩니다.

기록과 설정은 그대로 남습니다.

## 서버만 설치

앱에 Claude Code 로 한 일을 기록하는 서버가 들어 있어서, 대부분은 서버를 따로 설치하지 않아도 됩니다. Mac 에 로그인할 때 서버가 저절로 켜지고 앱을 열지 않아도 계속 기록하게 하려면 서버를 따로 설치하세요. Claude Code 연결과 기록 보기는 앱에서 할 수 있습니다. 앱이 없어도 서버가 켜져 있으면 브라우저에서 `http://127.0.0.1:45277` 을 열어 연결하고 기록을 볼 수 있습니다.

```bash
brew tap gmoon92/spyglass
brew trust gmoon92/spyglass
brew install gmoon92/spyglass/spyglass
brew services start spyglass     # 지금 켜고, 로그인할 때마다 켭니다
```

필요할 때만 켜려면 마지막 줄 대신 `spyglass start` 와 `spyglass stop` 을 씁니다.

둘 다 설치하면 앱은 이미 켜져 있는 서버를 씁니다. 서버는 따로 업데이트합니다.

```bash
brew update
brew upgrade gmoon92/spyglass/spyglass
brew services restart spyglass   # spyglass start 로 켰다면 대신 spyglass restart 를 씁니다
```

## 지우기

1. 설정(⌘,)의 「연결」에서 연결을 되돌립니다. 앱과 서버를 지운 뒤에는 할 수 없으니 먼저 합니다.
2. 앱을 종료(⌘Q)하고 터미널에 붙여 넣습니다.
   ```bash
   brew uninstall --cask spyglass-app
   ```
3. 서버를 따로 설치했다면 서버도 지웁니다.
   ```bash
   brew services stop spyglass
   brew uninstall spyglass
   ```
4. 기록은 이 Mac 의 `~/.spyglass/` 에 남아 있습니다. 기록까지 지우려면 아래 줄도 실행합니다. 지운 기록은 되살릴 수 없습니다.
   ```bash
   rm -rf ~/.spyglass
   ```

## Apple 공증을 받지 않은 앱입니다

Spyglass 는 무료 앱이고 유료 Apple 개발자 계정으로 서명하지 않아서, Apple 의 확인(공증)을 받지 않았습니다. 이런 앱은 처음 열 때 macOS 가 막습니다. Homebrew 로 설치하면 이 저장소의 설치 파일이 이 앱에 대해서만 그 차단을 풉니다. 무엇을 하는지는 [Casks/spyglass-app.rb](Casks/spyglass-app.rb) 에서 그대로 읽어 볼 수 있습니다.

## 더 알아보기

- [Spyglass 소개](https://github.com/gmoon92/claude-spyglass/blob/main/README_ko.md)
- [버전마다 달라진 점](https://github.com/gmoon92/claude-spyglass/releases)
- [문제 알리기](https://github.com/gmoon92/claude-spyglass/issues)
