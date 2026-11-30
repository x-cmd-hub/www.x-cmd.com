---
url: /ko/mod/cve/year.md
---
# x cve year

특정 연도에 게시된 CVE 둘러보기

## 예시

2024년에 게시된 모든 CVE를 스트림 출력(원본 TSV)

```sh
x cve year --tsv 2024
```

CVSS 점수 ≥ 9인 CVE만

```sh
x cve year --tsv 2024 --score 9
```

cve / ghsa / desc 에 'chromium' 이(가) 포함된 행 필터링(대소문자 구분 안 함)

```sh
x cve year --tsv 2024 --grep chromium
```

3년치를 한 번에 스트림 출력

```sh
x cve year --tsv 2023 2024 2025
```

## 사용법

```sh
x cve year
```