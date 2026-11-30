---
url: /ko/mod/line/uno.md
---
# x line uno

표준 입력에서 유일한 행을 찾아 출력하되 첫 번째 등장 순서를 유지합니다.

## 예시

두 숫자 목록과 추가 한 줄을 처리해 한 번만 나타나는 행을 출력합니다.

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

/bin 또는 /usr/bin 중 한 곳에만 한 번 나타나는 명령을 표시합니다.

```sh
{ ls /bin /usr/bin; } | x line uno
```

## 사용법

```sh
x line uno
```