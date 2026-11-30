---
url: /ko/mod/line/minus.md
---
# x line minus

표준 입력의 줄을 필터링하여 지정한 패턴과 일치하는 줄을 제거한다.

## 예시

1부터 5까지의 수열에서 '2'가 포함된 줄을 제거한다.

```sh
seq 5 | x line minus 2
```

수열에서 여러 줄(3, 5, 7)을 제거한다.

```sh
seq 10 | x line minus 3 5 7
```

## 사용법

```sh
x line minus
```