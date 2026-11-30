---
url: /ko/mod/line/fromcomma.md
---
# x line fromcomma

쉼표로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다.


::: tip
스크립팅: `fromcomma_`
:::


## 예시

쉼표로 구분된 값을 파싱하고 각각 새 줄에 출력한다.

```sh
x line fromcomma "a,b,c,d"
```

쉼표로 구분된 경로 목록을 파싱한다.

```sh
x line fromcomma "/usr/bin,/usr/local/bin,/bin"
```

## 사용법

```sh
x line fromcomma
```