---
url: /ko/mod/line/fromcolon.md
---
# x line fromcolon

콜론으로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다.


::: tip
스크립팅: `fromcolon_`
:::


## 예시

콜론으로 구분된 값을 파싱하고 각각 새 줄에 출력한다.

```sh
x line fromcolon "a:b:c:d"
```

PATH 환경 변수를 파싱한다.

```sh
x line fromcolon "$PATH"
```

## 사용법

```sh
x line fromcolon
```