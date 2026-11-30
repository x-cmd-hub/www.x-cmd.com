---
url: /ko/mod/line/from.md
---
# x line from

구분자로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다. 콜론, 쉼표, 공백을 구분자로 자동 감지한다.


::: tip
스크립팅: `from_`
:::


## 예시

콜론으로 구분된 문자열을 파싱한다.

```sh
x line from "a:b:c"
```

쉼표로 구분된 문자열을 파싱한다.

```sh
x line from "a,b,c"
```

## 사용법

```sh
x line from
```