---
url: /ko/mod/line/duo.md
---
# x line duo

표준 입력에서 중복된 행을 찾아 출력하되 두 번째 등장 순서를 유지합니다. 특정 필드를 검사하는 `-f field`와 사용자 지정 필드 구분자인 `-s separator`를 지원합니다.

## 예시

두 목록(1,2,3과 5,4,3)을 처리해 두 번째 등장에서 중복(3)을 출력합니다.

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

/bin 및 /usr/bin에서 두 번 이상 나타나는 명령을 표시합니다.

```sh
{ ls /bin /usr/bin; } | x line duo
```

## 사용법

```sh
x line duo
```