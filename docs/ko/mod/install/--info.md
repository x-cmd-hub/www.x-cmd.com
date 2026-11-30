---
url: /ko/mod/install/--info.md
---
# x install --info

소프트웨어의 설치 방법과 프로젝트 카드를 함께 출력


::: tip `x install --printinfo` 다음에 `x install --report`를 실행하는 것과 같습니다. 위쪽은 로컬 설치 방법,
아래쪽은 x-cmd-install-stat에서 가져온 프로젝트 카드입니다.
:::


## 예시

jq의 설치 방법과 프로젝트 카드 보기

```sh
x install --info jq
```

## 사용법

```sh
x install --info <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조회할 소프트웨어 이름 |
