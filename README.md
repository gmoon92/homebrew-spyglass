# homebrew-spyglass

[spyglass](https://github.com/gmoon92/claude-spyglass) — Claude Code 로컬 관측 도구의 Homebrew tap (macOS 전용).

## 설치

```bash
brew tap gmoon92/spyglass
brew trust gmoon92/spyglass      # 비공식 tap 은 한 번 신뢰해야 합니다(trust 명령이 없는 brew 면 건너뜁니다)

# 데스크톱 앱 (Dock 앱)
brew install --cask spyglass-app

# 서버만 (CLI + 백그라운드 서비스)
brew install spyglass
brew services start spyglass
```

## 업데이트

- 앱: 새 버전 알림에서 "지금 업데이트" (또는 `brew upgrade --cask spyglass-app`)
- 서버: `brew upgrade spyglass`

## 서명에 대해

무료 배포라 Apple Developer ID 서명·공증이 없습니다(ad-hoc 서명). cask 가 설치 직후 macOS 의
quarantine 표시를 지워 실행되게 합니다. 이 때문에 공식 homebrew/cask 가 아니라 이 tap 에서만 배포합니다.
