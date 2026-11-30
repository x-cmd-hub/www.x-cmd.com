---
url: /ko/mod/epoch/minus.md
---
# x epoch minus

타임스탬프 차이 계산 (읽기 쉬운 출력은 선택 사항)


::: tip
내 작업은 얼마나 걸렸나요? 시작할 때 `start=$(x epoch ms)`, 끝날 때 `x epoch minus "$start"`; -H 를 추가하면 1h30m 형식
:::

::: tip
두 타임스탬프를 비교하려면? `x epoch minus 1710000000 1700000000` 로 차이를 바로 얻습니다
:::


## 예시

예제: 해당 타임스탬프부터 현재까지의 초 수

```sh
x epoch minus 1710000000
```

예제: 두 타임스탬프의 차이 (10,000초)

```sh
x epoch minus 1710000000 1700000000
```

예제: 시간 차이를 1h30m 형식으로 출력

```sh
x epoch minus -H 1710000000
```

## 사용법

```sh
x epoch minus
```