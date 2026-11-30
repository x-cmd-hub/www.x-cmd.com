---
url: /ko/mod/env/untry.md
---
# x env untry

현재 셸 세션에서 지정한 패키지를 제거합니다. `x pkg untry` 기반입니다.

## 예시

현재 셸 세션에서 `try`의 bun과 go를 취소한다

```sh
x env untry bun go
```

## 사용법

```sh
x env untry [OPTIONS] <#n>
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
