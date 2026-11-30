---
url: /ko/mod/eget/detect-test.md
---
# x eget detect-test

상세 출력으로 점수 매기기 알고리즘 실행, 다운로드 없음

## 예시

현재 시스템에서 ripgrep 의 점수 결과 표시

```sh
x eget detect-test burntsushi/ripgrep
```

linux/amd64 에서 cli/cli 의 점수 결과 표시

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## 사용법

```sh
x eget detect-test [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-s`, `--system` |  | 대상 플랫폼 (기본값은 현재 시스템) |
| `-t`, `--tag` |  | 릴리스 버전 태그 지정 |
