---
url: /ko/mod/keyring/lock.md
---
# x keyring lock

선택 사항. macOS에서는 실제 잠금, 다른 OS는 no-op + 안내

## 예시

macOS에서는 실제 잠금. Linux / Windows는 데몬 관리로 no-op + 안내

```sh
x keyring lock
```

Windows 화면 잠금(macOS / Linux는 OS 고유의 Cmd-Ctrl-Q / Super-L 사용)

```sh
x keyring lock --screen
```

## 사용법

```sh
x keyring lock
```