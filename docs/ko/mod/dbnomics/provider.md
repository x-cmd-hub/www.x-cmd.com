---
url: /ko/mod/dbnomics/provider.md
---
# x dbnomics provider

데이터 제공자 조회

## 예시

예: 모든 데이터 제공자 나열

```sh
x dbnomics provider
```

예: 제공자 20개로 제한

```sh
x dbnomics provider --limit 20
```

예: ECB 제공자 상세 정보 가져오기

```sh
x dbnomics provider ECB
```

## 사용법

```sh
x dbnomics provider [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--limit` | 반환할 항목 수 |
| `--offset` | 건너뛸 항목 수 |
