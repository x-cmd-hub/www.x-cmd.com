---
url: /ko/mod/pkg/cookbook-1.md
---

# x pkg - 명령줄 도구 다운로드 및 관리

명령줄 도구 설치가 걱정되시나요? 복잡한 패키지 매니저를 쓰기 싫으신가요? `x pkg`는 그런 분들을 위해 만들어졌습니다! 엄선된 500개 이상의 도구를 root 권한 없이, 한 번의 클릭으로 설치해 바로 쓸 수 있습니다.

## 빠른 시작

한 줄로 도구를 설치합니다:

```sh
x pkg install jq       # jq 설치
x pkg install fzf     # fzf 설치
x pkg install bat     # bat 설치
```

## 세 가지 사용 모드

`x pkg`는 유연한 사용 방법을 제공합니다:

::::ul
:::li 직접 실행
설치 없이 바로 호출해서, 환경을 오염시키지 않습니다
```sh
x jq '.foo' data.json
```
:::

:::li 세션에서 사용
현재 셸 세션에서만 사용할 수 있습니다
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li 전역 설치
PATH에 영구적으로 추가되어 모든 셸에서 쓸 수 있습니다
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## 도구 검색

필요한 도구가 있는지 잘 모르겠다면 먼저 검색하세요:

```sh
x pkg search json      # JSON 관련 도구 검색
x pkg search git       # Git 관련 도구 검색
x pkg ls               # 사용 가능한 모든 도구 나열
```

## 도구 관리

설치된 도구를 관리하는 것도 간단합니다:

```sh
x pkg ls installed     # 설치된 도구 보기
x pkg rm <tool>        # 도구 삭제
x pkg upgrade          # 도구 업그레이드
```

## 도구 분류

`x pkg`는 자주 쓰이는 다양한 도구를 엄선해 제공합니다:

*   **개발 도구**: git, docker, kubectl
*   **텍스트 처리**: jq, yq, fzf, bat
*   **시스템 도구**: htop, btop, curl, wget
*   **네트워크 도구**: httpie, curlie

::: tip
모든 도구는 서로 다른 플랫폼에서 안정적으로 동작하도록 테스트하고 최적화했습니다. 의존성 문제를 걱정할 필요 없습니다!
:::
