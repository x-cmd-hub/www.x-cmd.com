---
url: /ko/mod/kev/cookbook-1.md
---

# x kev - 알려진 악용 취약점(KEV) 조회 도구

## 소개

`x kev` 모듈은 알려진 악용 취약점(KEV) 카탈로그를 조회하기 위한 명령줄 도구입니다. 이 도구는 두 가지 주요 기능을 제공합니다: 모든 KEV 취약점 나열, 상위 N개 KEV 취약점 나열.

## 사용법

`x kev` 모듈은 다음 하위 명령어를 지원합니다:

### `ls` 명령어

KEV 카탈로그의 모든 취약점을 나열합니다.

```bash
x kev ls
```

이 명령은 KEV 카탈로그의 모든 취약점 정보를 출력합니다.

### `top` 명령어

KEV 카탈로그의 상위 N개 취약점을 나열합니다.

```bash
x kev top <number>
```

`<number>`는 나열할 취약점의 개수입니다. 예를 들어 상위 100개 취약점을 나열하려면:

```bash
x kev top 100
```

이 명령은 KEV 카탈로그의 상위 N개 취약점 정보를 출력합니다.

## 사용 예시

다음은 `x kev` 모듈의 사용 예시입니다:

::::ul
:::li KEV 취약점 모두 나열하기
```bash
x kev ls
```
이 명령은 KEV 카탈로그의 모든 취약점을 나열합니다.
:::

:::li 상위 100개 KEV 취약점 나열하기
```bash
x kev top 100
```
이 명령은 KEV 카탈로그에서 영향력이 가장 큰 상위 100개 취약점을 나열합니다.
:::
::::

::: tip
KEV 카탈로그는 CISA(Cybersecurity and Infrastructure Security Agency)에서 제공하며, 실제 환경에서 악용이 확인된 취약점 정보를 담고 있습니다.
:::

## 더 알아보기

더 자세한 정보는 홈페이지 [https://x-cmd.com](https://x-cmd.com)을 방문해 보세요
