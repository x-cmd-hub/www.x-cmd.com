---
url: /ko/mod/line/args.md
---
# x line args

표준 입력의 줄을 n개씩 묶고 각 묶음을 셸 함수로 처리한다.

## 예시

2줄씩 묶고 "group 1 2", "group 3 4", "group 5 6"을 출력한다.

```sh
seq 6 | x line args -n 2 'echo group $1 $2'
```

3줄씩 묶고 "batch 1 2 3", "batch 4 5 6", "batch 7 8 9"을 출력한다.

```sh
seq 9 | x line args -n 3 'echo batch $1 $2 $3'
```

## 사용법

```sh
x line args
```