---
url: /ko/mod/eget/rate.md
---
# x eget rate

GitHub API 속도 제한 표시


::: tip GitHub만 지원됩니다. api.github.com은 남은 할당량을 반환하는 /rate_limit 엔드포인트를 제공합니다.
GitLab / Codeberg 는 HTTP 응답 헤더로만 속도 제한을 알리며 독립적인 조회 엔드포인트가 없어 지원되지 않습니다.

인증에는 EGET_GITHUB_TOKEN / GITHUB_TOKEN 을 사용합니다.
:::


## 예시

GitHub API 속도 제한 표시 (남음 / 한도 / 초기화 시간)

```sh
x eget rate
```

기본 github 와 동일한 짧은 이름

```sh
x eget rate gh
```

## 사용법

```sh
x eget rate
```