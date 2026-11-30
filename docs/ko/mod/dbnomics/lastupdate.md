---
url: /ko/mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

최근 업데이트된 데이터셋과 제공자 목록

## 예시

예: 최근 업데이트 목록

```sh
x dbnomics lastupdate
```

예: 데이터셋을 50개로 제한

```sh
x dbnomics lastupdate --datasets-limit 50
```

## 사용법

```sh
x dbnomics lastupdate [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--datasets-limit` | 반환할 데이터셋 수 (최대 100) |
| `--datasets-offset` | 건너뛸 데이터셋 수 |
| `--providers-limit` | 반환할 제공자 수 (최대 100) |
| `--providers-offset` | 건너뛸 제공자 수 |
