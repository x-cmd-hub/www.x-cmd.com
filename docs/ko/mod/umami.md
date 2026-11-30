---
url: /ko/mod/umami.md
---
# x umami

umami의 CLI


::: tip Umami Cloud 액세스 토큰 받기: https://umami.is/docs/cloud/api-key
- 대화형 환경에서 `x umami init` 로 설정을 초기화하세요. 설정은 로컬에 저장됩니다.
- `x umami --cfg token=<token>` 명령을 실행하여 액세스 토큰을 추가하세요.
- V2 API 엔드포인트: https://api.umami.is (클라우드) 또는 http://&lt;self-hosted&gt;/api (자체 호스팅 v2)
:::


## 예시

모든 웹사이트 나열 (기본 대화형 테이블)

```sh
x umami site ls
```

웹사이트를 CSV 형식으로 나열

```sh
x umami site ls --csv
```

웹사이트를 TSV 형식으로 나열

```sh
x umami site ls --tsv
```

웹사이트를 JSON 형식으로 나열

```sh
x umami site ls --json
```

웹사이트를 YAML 형식으로 나열

```sh
x umami site ls --yml
```

웹사이트 생성

```sh
x umami site create mysite example.com
```

웹사이트 통계 가져오기

```sh
x umami site stat x-cmd
```

웹사이트 통계를 JSON으로 가져오기

```sh
x umami site stat x-cmd --json
```

페이지뷰 가져오기

```sh
x umami site pv x-cmd
```

일별 페이지뷰 가져오기

```sh
x umami site pv x-cmd --unit day
```

현재 활성 사용자 가져오기

```sh
x umami site active x-cmd
```

URL 통계 가져오기

```sh
x umami site metric x-cmd --type url
```

국가 분포 가져오기

```sh
x umami site metric x-cmd --type country
```

브라우저 통계 가져오기

```sh
x umami site metric x-cmd --type browser
```

운영체제 통계 가져오기

```sh
x umami site metric x-cmd --type os
```

기기 통계 가져오기

```sh
x umami site metric x-cmd --type device
```

리퍼러 통계 가져오기

```sh
x umami site metric x-cmd --type referrer
```

웹사이트 이벤트 가져오기

```sh
x umami site event x-cmd
```

웹사이트 초기화 (모든 데이터 삭제)

```sh
x umami site reset x-cmd
```

이벤트 데이터 가져오기

```sh
x umami event ls x-cmd
```

이벤트 필드 통계 가져오기

```sh
x umami event field x-cmd
```

이벤트 통계 요약 가져오기

```sh
x umami event stat x-cmd
```

세션 통계 가져오기

```sh
x umami session stat x-cmd
```

현재 사용자 정보 가져오기

```sh
x umami me ls --me
```

사용자 팀 가져오기

```sh
x umami me ls --teams
```

사용자 웹사이트 가져오기

```sh
x umami me ls --websites
```

토큰과 엔드포인트 설정

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

현재 설정 보기

```sh
x umami --cur
```

대화형 설정

```sh
x umami init
```

팀 하위에 웹사이트 생성

```sh
x umami site create mysite example.com --teamId <team-id>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x umami cfg](/ko/mod/umami/cfg.md) | umami 모듈 설정 관리 |
| [x umami cur](/ko/mod/umami/cur.md) | 현재 세션을 관리하기 위한 Umami 모듈 설정 |
| [x umami init](/ko/mod/umami/init.md) | 대화형 양식을 사용하여 설정 초기화 |
| [x umami site](/ko/mod/umami/site.md) | 웹사이트 관리 및 추적 |
| [x umami event](/ko/mod/umami/event.md) | 이벤트 데이터 가져오기 |
| [x umami me](/ko/mod/umami/me.md) | 현재 사용자 정보, 팀, 웹사이트 가져오기 |
| [x umami session](/ko/mod/umami/session.md) | 세션 관련 작업 |
