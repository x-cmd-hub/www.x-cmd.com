---
url: /ko/mod/cwe/info.md
---
# x cwe info

id로 하나 이상의 CWE 레코드 조회 (전체 설명, 관련 약점, 완화 조치, 결과 등)

## 예시

CWE-79 (XSS)의 전체 레코드를 YAML 블록으로 출력

```sh
x cwe info CWE-79
```

순수 id 형식 (`CWE-` 접두사는 선택 사항)

```sh
x cwe info 79
```

한 번의 호출로 여러 CWE id 조회하기

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

id마다 JSON 한 줄 출력

```sh
x cwe info CWE-79 --json
```

표준 id만 출력 (파이프라인에 적합)

```sh
x cwe info CWE-79 --raw
```

## 사용법

```sh
x cwe info
```