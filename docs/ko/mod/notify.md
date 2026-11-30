---
url: /ko/mod/notify.md
---
# x notify

OS 기본 백엔드(macOS, Linux, Windows / WSL)를 사용하여 크로스 플랫폼 데스크톱 알림을 보냅니다


::: tip
백엔드 의존성: macOS에서는 osascript, Linux에서는 notify-send(libnotify), Windows / WSL에서는 PowerShell.
:::

::: tip
msg와 title의 따옴표와 역슬래시는 플랫폼에 맞게 자동으로 이스케이프됩니다.
:::

::: tip
macOS의 `display notification`은 사용자 정의 아이콘을 지원하지 않으며, macOS에서는 --icon이 무시됩니다.
:::


## 예시

예: 기본 제목으로 알림 보내기

```sh
x notify "build finished"
```

예: 사용자 정의 알림 제목 사용

```sh
x notify --title "Build" "build finished"
```

예: Linux/Windows에서 사용자 정의 아이콘 사용

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## 사용법

```sh
x notify <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 메시지 |
