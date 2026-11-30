---
url: /ko/mod/humantime/auto.md
---
# x humantime auto

입력 유형을 자동 감지하고 변환(기본 하위 명령)

## 예시

예: 정수는 자동으로 1h로 변환됩니다

```sh
x humantime 3600
```

예: 문자열은 자동으로 9000초로 변환됩니다

```sh
x humantime 2h30m
```

## 사용법

```sh
x humantime auto <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 시간 값(정수 → 읽기 쉬운 형식, 문자열 → 초) |
