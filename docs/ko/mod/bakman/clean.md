---
url: /ko/mod/bakman/clean.md
---
# x bakman clean

오래된 백업을 정리하고 최신 N개 유지

## 예시

예: 최신 백업 5개 유지(기본값)

```sh
x bakman clean /path/to/config.json
```

예: 최신 백업 10개 유지(사용자 지정)

```sh
x bakman clean /path/to/config.json 10
```

## 사용법

```sh
x bakman clean <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 백업을 정리할 파일 경로 |
| `#2` | 유지할 백업 수(기본값: 5) |
