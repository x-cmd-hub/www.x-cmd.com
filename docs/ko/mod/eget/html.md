---
url: /ko/mod/eget/html.md
---
# x eget html

GitHub 릴리스 페이지 HTML을 스크레이핑하여 릴리스 정보 획득 (API 속도 제한 시 대안)


::: tip api.github.com 이 속도 제한된 경우(인증 없는 60 req/hr 할당량을 모두 사용하면), download / use / snap 경로가 자동으로 이 HTML 스크레이핑 경로로 대체됩니다.
`x eget html <repo>` 는 API 를 거치지 않고 스크래퍼를 직접 호출하므로, 속도 제한 시 eget 이 실제로 무엇을 보는지 진단하기 편리합니다.

커뮤니티의 `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download` 와 비슷하지만, 여러 저장소 페이지에서 잘못된 일치를 막기 위해 owner/repo 를 패턴에 고정합니다.

출력은 API 경로와 동일한 `{tag_name, assets[]}` 형태의 JSON 객체이며, digest 는 비어 있고 size 는 0 입니다 (HTML 페이지에는 노출되지 않음).
:::


## 예시

최신 릴리스获取 (API 없이)

```sh
x eget html ljh-sh/zhhz
```

특정 태그获取

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## 사용법

```sh
x eget html [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 릴리스 버전 태그 지정 |
