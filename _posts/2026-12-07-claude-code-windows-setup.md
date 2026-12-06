---
title: "클로드 코드 설치부터 작업 환경까지, 비개발자의 윈도우 PC 세팅기"
date: 2026-12-07 06:10:00 +0900
category: AI 도구 사용기
tags: [Claude Code, 클로드코드설치, 바이브코딩, 윈도우, winget, GitHub CLI]
description: "코딩을 모르는 직장인이 새 윈도우 PC에 클로드 코드(Claude Code)와 Git, VS Code, GitHub CLI를 설치한 기록이에요. Claude가 명령어를 만들고 저는 붙여넣기만 한 과정과 익명 설정 팁을 정리했어요."
---

새 윈도우 PC에 **클로드 코드(Claude Code)**와 블로그 작업 도구를 설치했어요. 결론부터 말하면 **Claude가 무엇을 깔지 정하고 명령어를 만들어 줬고, 저는 PowerShell에 붙여넣고 로그인만 했어요.** 코딩을 몰라도 충분히 따라 할 수 있었어요. 이 글은 Claude와 함께 정리했어요.

## 먼저 알아 둘 것

- **클로드 코드는 무료 플랜으로는 못 써요.** Pro, Max 같은 유료 플랜이나 Console(API) 계정이 있어야 해요. 저는 Claude Pro를 쓰고 있어요.
- 윈도우 10(1809 이후)이나 윈도우 11이면 설치할 수 있어요.
- 이 글의 명령어는 2026년 12월에 확인한 공식 문서 기준이에요. 바뀔 수 있으니 설치 전에 [공식 설치 문서](https://code.claude.com/docs/en/setup)를 한 번 보세요.

## 이번에 설치한 것

| 프로그램 | 쉽게 말하면 | 왜 필요했나 |
|---|---|---|
| Git | 파일 변경 기록을 남기는 도구 | 블로그 글과 디자인 수정 이력 관리 |
| VS Code | 글과 코드를 편하게 보는 메모장 | 블로그 파일을 직접 열어 볼 때 |
| GitHub CLI | 명령어로 GitHub에 로그인하는 도구 | 블로그 저장소 내려받기와 올리기 |
| OBS Studio | 화면 녹화 프로그램 | AI가 일하는 화면을 쇼츠로 만들기 |
| Claude Code | 터미널에서 쓰는 Claude | 내 PC의 파일을 직접 다루는 작업 |

## 설치 방법: Claude가 만들고, 나는 붙여넣고

윈도우에는 **winget**이라는 프로그램 설치 도구가 기본으로 들어 있어요. 앱스토어를 명령어로 쓰는 느낌이에요. Claude가 만들어 준 명령어는 이런 모양이에요.

```powershell
winget install -e --id Git.Git
winget install -e --id Microsoft.VisualStudioCode
winget install -e --id GitHub.cli
winget install -e --id OBSProject.OBSStudio
winget install -e --id Anthropic.ClaudeCode
```

재미있었던 건, Claude가 제 화면을 보고 클릭은 할 수 있는데 **PowerShell에는 직접 글자를 칠 수 없다는 점**이었어요. 보안 때문에 터미널은 '클릭만' 허용돼 있대요. 그래서 Claude가 명령어를 만들어 주면 제가 복사해서 붙여넣고, 결과 화면은 Claude가 다시 확인하는 식으로 진행했어요.

### 클로드 코드는 설치 방법이 여러 개예요

공식 문서 기준으로 윈도우에서는 두 가지가 대표적이에요.

| 방법 | 업데이트 |
|---|---|
| 공식 설치 스크립트 (권장) | 알아서 자동 업데이트 |
| winget | 직접 해야 함 |

공식 설치 스크립트는 PowerShell에 이렇게 입력해요.

```powershell
irm https://claude.ai/install.ps1 | iex
```

winget으로 설치했다면 업데이트는 이렇게 해요.

```powershell
winget upgrade Anthropic.ClaudeCode
```

저는 다른 프로그램과 같이 winget으로 깔았어요. 그런데 Claude Code가 "새 버전이 있다"고 알려 줘서 `winget upgrade`를 해 봤더니, winget에는 아직 새 버전이 안 올라와 있었어요. 공식 문서에도 winget은 새 버전이 늦게 올라올 수 있다고 나와 있어요. **업데이트를 신경 쓰기 싫으면 공식 설치 스크립트가 더 편해요.**

설치가 끝나면 터미널을 새로 열고 `claude --version`을 입력해 버전 숫자가 나오면 성공이에요. 처음 `claude`를 실행하면 브라우저가 열리고, Claude 계정으로 로그인하면 끝나요.

## 익명으로 쓰는 사람을 위한 설정 두 가지

저는 블로그를 익명으로 운영해서 이 부분이 중요했어요.

1. **Git에 남는 이름 바꾸기**: Git은 파일을 올릴 때마다 "누가 올렸는지" 기록을 남기고, 공개 저장소면 누구나 볼 수 있어요. 그래서 이름은 `MunjiLab`으로, 이메일은 GitHub이 주는 **비공개용 noreply 주소**로 설정했어요.
   ```powershell
   git config --global user.name "MunjiLab"
   git config --global user.email "아이디@users.noreply.github.com"
   ```
   noreply 주소는 GitHub 설정의 Emails 메뉴에서 확인할 수 있어요.
2. **PC 사용자 폴더 이름 확인**: 윈도우 사용자 폴더(`C:\Users\이름`)에 실명이 들어가 있으면, 화면 녹화나 오류 메시지에 그대로 찍혀요. 제 새 PC는 다행히 실명이 아니었어요.

## CLAUDE.md: Claude에게 주는 작업 안내서

블로그 폴더에 **CLAUDE.md**라는 파일을 하나 만들었어요. Claude Code가 이 폴더에서 일할 때마다 먼저 읽는 안내서예요. 저희는 이런 규칙을 적어 뒀어요.

- 승인하지 않은 글이나 디자인은 실제 사이트에 올리지 않기
- 검색엔진 소유 확인 파일은 절대 지우지 않기
- 실명, 회사, 업무 내용은 글과 파일 어디에도 넣지 않기
- 의약품 글에는 전문의 상담 안내 넣기, 광고 글은 광고라고 밝히기

한 번 적어 두면 매번 같은 말을 반복할 필요가 없어서 편해요.

## PC를 꺼 둬도 Claude가 일하게

마지막으로 **클라우드에서 돌아가는 Claude가 GitHub에 직접 올릴 수 있게** 연결했어요. Claude GitHub 앱을 설치할 때 '모든 저장소'가 아니라 **블로그 저장소 하나만** 고르는 게 포인트예요. 덕분에 제가 출근해 있어 집 PC가 꺼져 있어도 Claude가 글 초안을 미리보기로 올려 둘 수 있어요.

## 시행착오

- **OBS를 두 번 켜면 경고 창이 떠요.** Claude가 이미 켜져 있는 OBS를 다시 실행했다가 "이미 실행 중" 창이 떴어요.
- **녹화 중단 버튼이 Claude 클릭으로 안 먹힌 적이 있어요.** 녹화를 켜 두고 잊으면 파일이 계속 커지니, 마지막에 사람이 꼭 확인해야 해요.
- **메신저 알림 끄기**: 화면 녹화를 할 거라면 알림부터 꺼 두세요. 저는 녹화 중에 카카오톡 창이 잠깐 떠서 편집으로 잘라냈어요.

## 정리

- 클로드 코드는 **유료 플랜 + 명령어 한 줄**이면 설치돼요.
- 비개발자라도 **"Claude가 명령어를 만들고, 나는 붙여넣고 확인한다"** 방식이면 충분했어요.
- 익명으로 운영한다면 **Git 이름과 이메일부터** 바꿔 두세요.

다음에는 이 환경으로 실제로 무엇을 만들고 있는지 이어서 기록할게요.

---

**함께 보면 좋은 글**
- [Claude와 블로그 만들기 ④ 블로그 리브랜딩, 이름부터 디자인까지](/posts/claude-blog-4/)
- [Claude와 블로그 만들기 ① 티스토리 대신 GitHub Pages를 고른 이유](/posts/claude-blog-1/)

**출처**
- Claude Code 공식 문서, Advanced setup: https://code.claude.com/docs/en/setup (설치 명령어, 지원 윈도우 버전, 필요한 플랜, winget 업데이트 방법)
- winget 패키지 ID 확인: https://winstall.app (Git.Git, Microsoft.VisualStudioCode, GitHub.cli, OBSProject.OBSStudio)
