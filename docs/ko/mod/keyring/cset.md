---
url: /ko/mod/keyring/cset.md
---
# x keyring cset

iCloud Keychain에 쓰기(macOS 전용). Apple 기기와 동기화됩니다


::: tip
시스템 설정에서 iCloud Keychain을 활성화해야 합니다. Linux / Windows에서는 `x keyring cset`이 즉시 종료 코드 64로 종료됩니다
:::


## 사용법

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | service 이름 |
| `#2` | password(생략하면 stdin / tty 프롬프트에서 읽습니다) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 이름(기본값 x-cmd-keyring, Apple 기기 간 공유) |
