---
url: /ko/mod/keyring/get.md
---
# x keyring get

키체인에서 이미 저장된 비밀번호를 가져오기

## 예시

namespace 기본값은 x-cmd-&lt;UID&gt;이며, 다른 namespace의 항목을 읽으려면 --ns를 사용합니다

```sh
x keyring get --ns alice github
```

## 사용법

```sh
x keyring get [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | service 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 이름(기본값 x-cmd-&lt;UID&gt;) |
