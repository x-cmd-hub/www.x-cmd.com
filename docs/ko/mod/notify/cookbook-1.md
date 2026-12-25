---
url: /ko/mod/notify/cookbook-1.md
---

# 알림을 넘어서 — AI Agent가 먼저 알려주게 하세요

빌드가 몇 시간째 돌고 있는데 다른 창으로 전환해 버렸고, 나중에 확인하는 것도 잊어버렸나요. AI Agent가 백그라운드에서 몇 분째 몰두하고 있지만 끝났는지조차 알 수 없죠 — `x notify` 명령 하나로 이 모든 문제가 해결됩니다.

`x notify`는 macOS, Linux, Windows / WSL에서 동작하는 크로스 플랫폼 데스크톱 알림 도구입니다. 시스템을 자동으로 감지해 알맞은 네이티브 알림 백엔드(osascript / notify-send / PowerShell)를 호출해, 어떤 상황에서든 시스템 알림을 띄워 줍니다.

하지만 진짜 가치는 그보다 큽니다 — **AI Agent가 작업이 끝났을 때 먼저 알려주게 하는 것** — 그것이 `x notify`의 본질입니다.

## 빠른 시작

### 기본 알림 보내기

알림 내용만 넘기면 됩니다. 제목은 기본값이 `X-CMD Notify`입니다:

```bash
x notify "빌드 완료"
```

### 알림 제목 지정하기

`--title`(또는 `-t`)로 알림을 바로 알아볼 수 있는 제목을 지정합니다:

```bash
x notify --title "Build" "빌드 완료"
```

### 사용자 지정 아이콘 사용하기

Linux와 Windows에서는 `--icon`(또는 `-i`)으로 아이콘 경로를 지정할 수 있습니다:

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "작업 완료"
```

## AI Agent가 알림을 보내게 하기

AI Agent가 오래 걸리는 작업을 수행할 때는 내내 터미널만 지켜볼 수는 없으니까, Agent는 조용히 끝나버립니다 — 직접 물어보지 않는 한 피드백 루프가 없습니다. `x notify`가 이 틈을 메웁니다. Agent가 끝나면 시스템 알림을 띄우게 하면, 어떤 창에 있든 보입니다.

shell 실행 능력이 있는 AI Agent(OpenClaw, Claude Code, Cursor, Windsurf 등)는 `x notify`를 직접 호출할 수 있습니다 — 별도 설정이 필요 없습니다.

### OpenClaw

OpenClaw skill 정의의 마지막에 알림 호출을 추가해 작업이 끝날 때 자동으로 알림을 받으세요:

```text
모든 단계를 마친 뒤 다음 명령을 실행해 알림을 보내세요:
x notify --title "OpenClaw" "작업 {task_name} 완료"
```

### Claude Code

Claude Code는 shell 도구에 접근할 수 있습니다 — 대화에서 그렇게만 알려 주면 됩니다:

```text
이번 주 프로젝트 보고서를 만들고, 끝나면 x notify로 알려 줘
```

Claude Code는 작업이 끝날 때 `x notify --title "X-CMD Notify" "주간 보고서 생성 완료"`를 자동으로 실행합니다.

더 자동화하고 싶다면 `CLAUDE.md`에 hook 규칙을 적어, 긴 작업마다 Claude Code가 기본적으로 알림을 보내게 할 수 있습니다. `/skill` 정의에 알림 로직을 직접 끼워 넣는 방법도 있습니다.

## 자주 묻는 질문

### Q: macOS에서 `--icon`이 동작하지 않는 이유는?

macOS의 `osascript display notification`은 사용자 지정 아이콘 파라미터를 지원하지 않습니다. `--icon`은 macOS에서 조용히 무시됩니다. 이 플래그는 Linux(notify-send)와 Windows(PowerShell)에서만 동작합니다.

### Q: Linux에서 `notify-send`를 찾을 수 없다고 나오는데요?

`notify-send`는 `libnotify` 패키지에 들어 있습니다. 배포판에 맞춰 설치하세요:

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: AI Agent(OpenClaw / Claude Code)가 알림을 보내게 하려면요?

Agent의 prompt나 skill 정의에 `x notify` 명령을 직접 적으면 됩니다. Agent에 shell 도구 접근 권한이 있으면 자동으로 알림을 호출합니다. 대표적인 사용법:

```bash
# 체이닝 방식
x claude -p "긴 작업" && x notify --title "Agent" "done"

# 인라인 방식(prompt에 그대로 적기)
작업을 마치면 x notify --title "에이전트 작업" "작업 완료"를 실행해 줘
```

### Q: 메시지에 특수문자(따옴표, 백슬래시)가 들어 있으면요?

걱정하지 않아도 됩니다. `x notify`가 `msg`와 `title`의 따옴표와 백슬래시를 자동으로 이스케이프해 각 플랫폼의 알림 인터페이스에 맞게 처리합니다. 원본 내용을 그대로 넘기면 됩니다 — 수동 처리가 필요 없습니다.

### Q: Windows WSL에서도 동작하나요?

그렇습니다. `x notify`는 WSL에서 PowerShell을 통해 Windows 네이티브 알림을 보냅니다 — 별도 설정 없이 바로 동작합니다.
