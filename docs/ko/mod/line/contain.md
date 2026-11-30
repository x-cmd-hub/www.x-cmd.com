---
url: /ko/mod/line/contain.md
---
# x line contain

파일 또는 표준 입력에 대상 문자열이 있는지 확인하고, 발견되면 0을 반환한다.

## 예시

파일에 "pattern"이 있는지 확인하고, 있으면 "found"를 출력한다.

```sh
x line contain pattern /path/to/file && echo "found"
```

## 사용법

```sh
x line contain
```