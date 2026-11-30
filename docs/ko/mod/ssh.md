---
url: /ko/mod/ssh.md
---
# x ssh

원격 호스트에 x-cmd 도구를 배포하는 강화된 SSH 연결을 제공합니다.

## 예시

예: 원격 호스트에 x-cmd 도구 배포

```sh
x ssh setup user@hostname
```

## 사용법

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 호스트 |
| `#n` | `ssh` 하위 명령 또는 옵션을 확장 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ssh setup](/ko/mod/ssh/setup.md) | 원격 호스트에 x-cmd 도구 배포 |
