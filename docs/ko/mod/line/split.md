---
url: /ko/mod/line/split.md
---
# x line split

지정된 구분자로 문자열을 나누고 각 요소를 새 줄에 출력한다.


::: tip
스크립팅: `split_`
:::


## 예시

세미콜론으로 구분된 문자열을 나눈다.

```sh
x line split ";" "a;b;c"
```

여러 글자로 된 구분자로 나눈다.

```sh
x line split "::" "one::two::three"
```

## 사용법

```sh
x line split
```