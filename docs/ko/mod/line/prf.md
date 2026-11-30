---
url: /ko/mod/line/prf.md
---
# x line prf

printf 스타일의 형식 문자열로 표준 입력의 각 줄을 서식화하여 출력한다.

## 예시

각 줄에 "item_" 접두사를 붙인다.

```sh
seq 3 | x line prf "item_%s\n"
```

사용자 지정 패턴으로 각 줄을 서식화한다.

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## 사용법

```sh
x line prf
```