---
url: /ko/mod/cve/recent.md
---
# x cve recent

가장 최근에 게시된 CVE 보여주기

## 예시

가장 최근에 게시된 CVE 20개를 표시합니다 (기본값 N=20)

```sh
x cve recent
```

최근 CVE 100개를 표시합니다

```sh
x cve recent -n 100
```

파이프를 위해 원본 TSV를 출력합니다

```sh
x cve recent --tsv -n 50
```

## 사용법

```sh
x cve recent
```