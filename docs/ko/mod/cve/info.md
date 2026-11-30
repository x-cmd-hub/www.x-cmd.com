---
url: /ko/mod/cve/info.md
---
# x cve info

id로 CVE 레코드 한 개 이상 조회(연도별 경량 캐시, 빠른 필드만)

## 예시

단일 CVE 조회

```sh
x cve info --yml CVE-2024-0001
```

여러 CVE를 한 번에 조회하며, 연도별 파일은 병렬로 다운로드됨

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

원본 TSV로 출력 (파이프에 적합)

```sh
x cve info --tsv CVE-2024-0001
```

## 사용법

```sh
x cve info
```