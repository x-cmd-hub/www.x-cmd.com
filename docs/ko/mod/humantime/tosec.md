---
url: /ko/mod/humantime/tosec.md
---
# x humantime tosec

읽기 쉬운 형식을 초로 변환(기본은 정수, --decimal로 소수점 표시)


::: info
`mo`(월)나 `y`(년)는 허용하지 않습니다 — 모호성을 피하고 파싱을 명확히 하기 위해 `tosec_`는 순수 시간 단위만 처리합니다.
:::


## 예시

예: 2h30m을 9000초(정수)로

```sh
x humantime tosec 2h30m
```

예: 소수점 출력 9000.000

```sh
x humantime tosec --decimal 2h30m
```

예: 1일을 86400초로

```sh
x humantime tosec 1d
```

## 사용법

```sh
x humantime tosec <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 시간 문자열(예: 1d, 2h30m, 90s) |
