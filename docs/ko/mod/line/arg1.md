---
url: /ko/mod/line/arg1.md
---
# x line arg1

표준 입력의 각 줄을 한 줄씩 $1로 셸 함수에 전달한다.

## 예시

각 줄에 "item" 접두사를 붙인다("item 1", "item 2" 등을 출력).

```sh
seq 5 | x line arg1 'echo item $1'
```

각 줄을 처리하고 $1 값을 표시한다.

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## 사용법

```sh
x line arg1
```