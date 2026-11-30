---
url: /ko/mod/coin.md
---
# x coin

CoinPaprika 공개 API를 통해 시가총액 상위 100개 암호화폐를 확인합니다


::: tip 시장 데이터는 CoinPaprika 공개 API에서 가져옵니다 (API 키 불필요).
결과는 60초 동안 캐시되어 무료 등급의 속도 제한을 훨씬 밑돌게 됩니다.
:::


## 예시

예: 시가총액 상위 100개 암호화폐 보기

```sh
x coin
```

예: 대화형 앱에서 시세 보기

```sh
x coin --app
```

예: 시세를 CSV 형식으로 출력

```sh
x coin --csv
```

예: 시세를 JSON 형식으로 출력

```sh
x coin --json
```
## 소개



coin 모듈은 x-cmd 팀이 CoinCap API 를 기반으로 Shell 과 AWK 로 감싼 CoinCap CLI 모듈입니다. CoinCap 플랫폼의 실시간 정보를 가볍고 효율적으로 얻는 것이 목표입니다.



## 주요 기능
- x-cmd 의 모듈 중 하나로, coin 모듈은 별도 설치 없이 바로 쓸 수 있는 완전한 기능과 친절한 명령줄 완성을 제공합니다.
- coin 모듈은 명령 설계에서 x-cmd CLI 의 설계 철학이 따라 다른 x-cmd CLI 와도 일관성을 유지합니다.
- x-cmd 의 TUI 시스템을 활용해 일관되고 쓰기 쉬운 명령줄 인터페이스를 제공합니다.
- x-cmd 의 jo 모듈과 결합해 반환된 정보를 걸러내 통합한 뒤, 더 읽기 쉬운 형태로 바꾸어 사용자 경험을 높입니다.

## 사용법

```sh
x coin
```