---
url: /ko/mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

게이트웨이 서비스 상태 표시


::: tip 기본적으로 Overview / Heartbeat / IM Connections / Cron Jobs 를 포함한 사람이 읽기 쉬운 블록 형식으로 출력합니다.
기계 판독이 필요한 경우 `x claw status --yaml` 을 사용하세요.
:::


## 예시

시나리오: 게이트웨이가 실행 중인지 빠르게 확인하고 IM 연결 및 에이전트 상태를 확인합니다

```sh
x claw status
```

시나리오: 스크립트에서 파싱할 수 있도록 YAML을 출력합니다

```sh
x claw status --yaml
```

## 사용법

```sh
x claw status [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yaml` | 기계 판독 가능한 YAML 출력(기존 x claw status 동작과 동일) |
