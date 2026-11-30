---
url: /ko/mod/coincap.md
---
# x coincap

CoinCap은 1,000개 이상의 암호화폐에 대한 실시간 가격을 제공하는 플랫폼입니다.

CoinCap API를 기반으로 이 모듈은 CoinCap의 풍부한 데이터 소스를 터미널로 직접 가져옵니다.

몰입형 대화형 경험(TUI)과 유연한 데이터 질의 기능을 제공하며, JSON/CSV 출력을 지원하므로 스크립트 개발과 자동 분석이 편리합니다.


::: tip
CoinCap apikey 받기: https://pro.coincap.io/dashboard
:::


## 예시

예: CoinCap에서 실시간 암호화폐 시장 데이터를 가져오기

```sh
x coincap
```

예: 대화형 앱에서 실시간 데이터 보기

```sh
x coincap --app
```

예: 시장 데이터를 JSON 형식으로 출력

```sh
x coincap --json
```

예: 시장 데이터를 CSV 형식으로 출력

```sh
x coincap --csv
```

예: API 설정을 대화형으로 초기화

```sh
x coincap init
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x coincap init](/ko/mod/coincap/init.md) | 대화형 모드로 설정을 초기화합니다 |
| [x coincap --cfg](/ko/mod/coincap/--cfg.md) | apikey 등 설정 항목을 관리합니다 |
| [x coincap --cur](/ko/mod/coincap/--cur.md) | 현재 세션 기본값 관리 |
