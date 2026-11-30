---
url: /ko/mod/cve/detail.md
---
# x cve detail

CVEProject/cvelistV5 에서 전체 원본 레코드 가져오기(영향 제품, CWE, 참조, 지표, 타임라인, ADP)

## 예시

완전한 업스트림 레코드를 가져오기 — yml 블록: 메타데이터, 설명, 영향을 받는 제품, CWE, CVSS, 참조, 타임라인, ADP

```sh
x cve detail --yml CVE-2024-0001
```

업스트림 원본 JSON 스트리밍

```sh
x cve detail --json CVE-2024-0001
```

영향을 받는 제품/버전 쌍마다 TSV 한 행 (id / state / vendor / product / version / cwe / score / vector / desc)

```sh
x cve detail --tsv CVE-2024-0001
```

한 번의 호출로 여러 레코드 가져오기

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## 사용법

```sh
x cve detail
```