---
url: /ko/mod/line/wrap.md
---
# x line wrap

표준 입력의 각 줄에 접두사와 접미사를 붙인다.


::: tip
스크립팅: `wrap_`
:::


## 예시

각 줄을 대괄호로 감싼다.

```sh
seq 3 | x line wrap "[" "]"
```

각 줄을 큰따옴표로 감싼다.

```sh
seq 3 | x line wrap "\"" "\""
```

## 사용법

```sh
x line wrap
```