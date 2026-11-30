---
url: /ko/mod/keyring/cget_.md
---
# x keyring cget_

스크립트 친화적인 cget — iCloud Keychain에서 변수로 읽습니다. 스크립트에서 바이트 단위로 왕복할 때 적합합니다


::: tip
`cget`와의 차이: 표준 출력 대신 셸 변수에 기록하므로 `$()`에서 오는 끝 개행 문제가 없습니다
:::


## 사용법

```sh
x keyring cget_ [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | service 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 이름(기본값 x-cmd-keyring, Apple 기기 간 공유) |
