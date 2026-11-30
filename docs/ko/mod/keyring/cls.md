---
url: /ko/mod/keyring/cls.md
---
# x keyring cls

iCloud Keychain 나열(macOS 전용)


::: tip
`security dump-keychain` 출력을 파싱합니다(기본 검색 목록에 iCloud가 포함됩니다). `ls`와 동일하게 필터링합니다. 기본은 현재 namespace이며 `-a`로 모두 표시합니다.
:::


## 사용법

```sh
x keyring cls [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 선택적 service 필터 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 이름(기본값 x-cmd-keyring, Apple 기기 간 공유) |
| `-a`, `--all` | 모든 namespace 나열 |
