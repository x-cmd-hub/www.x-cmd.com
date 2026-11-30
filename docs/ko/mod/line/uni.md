---
url: /ko/mod/line/uni.md
---
# x line uni

표준 입력의 행을 중복 제거하고 각 행의 첫 번째 등장만 출력합니다. O(1) 조회를 위해 집합을 사용하므로 `sort | uniq`보다 빠릅니다.

## 예시

두 숫자 목록(1, 2, 3과 3, 2, 1)의 중복을 제거해 고유한 수열 1, 2, 3을 출력합니다.

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

/bin 및 /usr/bin의 모든 명령을 보여주되 각 명령은 한 번만 나열합니다.

```sh
{ ls /bin /usr/bin; } | x line uni
```

## 사용법

```sh
x line uni
```