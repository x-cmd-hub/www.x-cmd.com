---
url: /ko/mod/line/fromeq.md
---
# x line fromeq

등호로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다. 환경 변수 같은 `key=value` 쌍을 파싱하는 데 유용하다.


::: tip
스크립팅: `fromeq_`
:::


## 예시

등호로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다.

```sh
x line fromeq "a=b=c"
```

환경 변수를 파싱한다(예: HOME=/home/user).

```sh
x line fromeq "$HOME"
```

## 사용법

```sh
x line fromeq
```