---
url: /ko/mod/epoch/now.md
---
# x epoch now

타임스탬프가 현재로부터 일정 기간 내에 있는지 확인 (--le 및/또는 --ge 지정 필요)


::: tip
cron 작업이 너무 자주 실행되나요? 스크립트에서 `x epoch now --le 1m $(cat ts.txt)` 는 1분 이내가 아니면 종료 코드 1을 반환합니다
:::

::: tip
정수 epoch 은 초 정밀도를 쓰고, 소수점이 있는 epoch (예: 1710000000.123) 은 자동으로 밀리초 정밀도를 사용하며 is 도 이를 감지합니다
:::


## 예시

예제: 타임스탬프가 최근 5분 이내인지 확인 (일반적인 토큰 만료 검사)

```sh
x epoch now --le 5m 1710000000
```

예제: 타임스탬프 경과 시간이 10분~1시간인지 확인

```sh
x epoch now --le 1h --ge 10m 1710000000
```

예제: 사용자 캐시 디렉터리 타임스탬프에 30일 TTL 적용

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## 사용법

```sh
x epoch now
```