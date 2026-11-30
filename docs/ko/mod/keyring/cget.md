---
url: /ko/mod/keyring/cget.md
---
# x keyring cget

iCloud Keychain 읽기(macOS 전용, `c` = cloud). 로그인 키체인을 우회하고 Apple 기기 간에 동기화됩니다

## 사용법

```sh
x keyring cget [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | service 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 이름(기본값 x-cmd-keyring, Apple 기기 간 공유) |
