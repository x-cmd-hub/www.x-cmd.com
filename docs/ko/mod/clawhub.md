---
url: /ko/mod/clawhub.md
---
# x clawhub

ClawHub는 OpenClaw 팀이 제공하는 스킬 마켓플레이스로, 엄선된 고품질 스킬 패키지를 모아 놓았습니다.

clawhub 모듈은 ClawHub 플랫폼 API를 위한 x-cmd의 가벼운 CLI 래퍼로, 스킬 검색, 조회, 다운로드, 게시 및 관리를 지원합니다.


::: tip 중국 지역 사용자는 기본적으로 화상엔진(Huoshang Engine)이 제공하는 미러 사이트(cn.clawhub-mirror.com)를 통해 가속됩니다.
미러에는 동기화 지연이 발생할 수 있어 새로 게시된 스킬을 일시적으로 사용할 수 없을 수 있습니다.

메인 사이트로 돌아가려면 `x clawhub --cfg endpoint="https://clawhub.ai"` 를 실행하세요.
:::

::: tip
게시 등 인증이 필요한 기능을 사용하려면 먼저 `x clawhub login` 을 실행해 토큰을 설정하세요
:::

::: tip
ClawHub API - https://clawhub.ai/api/v1/openapi.json
:::


## 예시

최신 스킬 목록 둘러보기

```sh
x clawhub explore
```

인기 스킬 Top 10 보기

```sh
x clawhub explore --sort trending --limit 10
```

http 를 포함하는 스킬 검색

```sh
x clawhub search "http"
```

스킬 상세 정보 보기

```sh
x clawhub skill get ontology
```

스킬 패키지를 파일로 다운로드

```sh
x clawhub download ontology -o ./ontology.zip
```

토큰으로 로그인

```sh
x clawhub login clh_xxxx
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x clawhub --cfg](/ko/mod/clawhub/--cfg.md) | 설정 항목 관리 (보기/설정/삭제) |
| [x clawhub --cur](/ko/mod/clawhub/--cur.md) | 현재 적용 중인 설정 값을 봅니다 |
| [x clawhub login](/ko/mod/clawhub/login.md) | ClawHub 계정 로그인 |
| [x clawhub logout](/ko/mod/clawhub/logout.md) | ClawHub 계정 로그아웃 |
| [x clawhub whoami](/ko/mod/clawhub/whoami.md) | 현재 로그인한 계정 정보를 봅니다 |
| [x clawhub account](/ko/mod/clawhub/account.md) | 계정 관리 (whoami/login/logout) |
| [x clawhub explore](/ko/mod/clawhub/explore.md) | 최신 스킬 목록 둘러보기 |
| [x clawhub search](/ko/mod/clawhub/search.md) | ClawHub 스킬 마켓플레이스 검색 |
| [x clawhub skill](/ko/mod/clawhub/skill.md) | 스킬 관리 (검색/가져오기/게시/삭제/이전) |
| [x clawhub download](/ko/mod/clawhub/download.md) | 스킬 패키지 다운로드 |
| [x clawhub check](/ko/mod/clawhub/check.md) | 게시 전 문제를 확인하도록 로컬 스킬 디렉터리 검사 |
| [x clawhub preview](/ko/mod/clawhub/preview.md) | /tmp에 스킬 게시 미리보기를 만듭니다 |
| [x clawhub publish](/ko/mod/clawhub/publish.md) | 전체 게시 워크플로 (check -&gt; preview -&gt; upload) |
