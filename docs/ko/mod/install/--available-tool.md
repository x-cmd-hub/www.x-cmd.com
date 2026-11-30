---
url: /ko/mod/install/--available-tool.md
---
# x install --available-tool

현재 환경에서 사용할 수 있는 패키지 관리자 조회

## 예시

지원되는 모든 패키지 관리자 목록 표시(미설치 항목 포함)

```sh
x install --available-tool
```

설치된 패키지 관리자만 목록 표시

```sh
x install --available-tool --installed
```

## 사용법

```sh
x install --available-tool [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--installed` | 설치된 패키지 관리자만 표시 |
| `--printname` | 도구 이름만 출력 |
| `--tsv` | TSV 형식으로 출력 |
| `--csv` | CSV 형식으로 출력 |
| `--app` | 대화형 앱 모드로 보기 |
