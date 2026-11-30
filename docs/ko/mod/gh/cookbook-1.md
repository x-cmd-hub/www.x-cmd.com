---
url: /ko/mod/gh/cookbook-1.md
---

# 기본 사용법


::: tip
바퀴를 새로 발명할 이유가 있나요? gh와 비교하면 어떤 장점이 있나요?
:::

1. `x gh`는 내부적으로 아주 오래(2021년부터) 쓰였고, 많은 기능이 녹아 있습니다.
2. 부피가 가볍습니다. x-cmd의 1MB 설치 패키지에 통째로 들어 있고, 의존성은 curl뿐입니다.
3. TUI와 조작 감각을 더 일관되게 만들고 싶었습니다. gitlab, gitee, codeberg, gitea, forgejo의 CLI도 같은 디자인으로 완성했습니다.

## x-cmd의 pkg가 gh 패키지를 준비합니다

참고로 x-cmd는 공식 gh 명령어도 편하게 쓸 수 있도록 지원합니다:

::::ul
::: li 공식 `gh` 패키지 활성화

```bash
x env use gh
```
:::

::: li 현재 세션에서 `gh` 사용

```bash
x env try gh  # 현재 세션에서만 활성화
```
:::
::::
