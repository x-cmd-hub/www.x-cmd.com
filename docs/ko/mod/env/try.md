---
url: /ko/mod/env/try.md
---
# x env try

현재 셸 세션에서 지정한 패키지를 임시로 사용합니다. `x pkg try` 기반입니다.

## 예시

현재 셸 세션에서 jq의 기본 버전을 사용한다

```sh
x env try jq
```

현재 셸 세션에서 bun의 기본 버전과 go의 1.17.13 버전을 사용한다

```sh
x env try bun go=1.17.13
```

## 사용법

```sh
x env try [OPTIONS] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | pkg 애플리케이션 및 버전, 형식: &lt;패키지 이름&gt;=&lt;버전 번호&gt; |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |
