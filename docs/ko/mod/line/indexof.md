---
url: /ko/mod/line/indexof.md
---
# x line indexof

파일 또는 표준 입력에서 대상 문자열이 포함된 첫 줄의 줄 번호를 찾는다.


::: tip
스크립팅: `indexof_`(`--awk`/`--sh` 모드 지원)
:::


## 예시

표준 입력에서 "hello"의 줄 번호를 찾는다.

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

파일에서 "pattern"의 줄 번호를 찾는다.

```sh
x line indexof pattern /path/to/file
```

## 사용법

```sh
x line indexof
```