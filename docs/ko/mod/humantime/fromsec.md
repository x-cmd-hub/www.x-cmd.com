---
url: /ko/mod/humantime/fromsec.md
---
# x humantime fromsec

초를 읽기 쉬운 형식으로 변환(예: 3600 → 1h)

## 예시

예: 3600초를 1h로

```sh
x humantime fromsec 3600
```

예: 3661.5초를 1h1m1.5초로

```sh
x humantime fromsec 3661.5
```

## 사용법

```sh
x humantime fromsec <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 초(소수 가능, 예: 3661.5) |
