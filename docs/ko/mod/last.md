---
url: /ko/mod/last.md
---
# x last

다양한 출력 형식과 필터링을 지원하는 강화된 `last` 명령입니다.

사용자 로그인/로그아웃 기록, 시스템 재부팅, 세션 지속 시간을 표시합니다.

CSV, JSON, 대화형 UI, 트리 보기 형식을 지원합니다.



TTY 모드에서는 --all과 --login이 쉽게 선택할 수 있는 대화형 선택기를 사용합니다.

## 예시

대화형 보기(TTY 기본값) / CSV 형식(파이프)

```sh
x last
```

로그인 기록을 JSON 형식으로 출력

```sh
x last --json
```

로그인 기록을 CSV 형식으로 출력

```sh
x last --csv
```

시스템 재부팅 기록만 표시

```sh
x last --reboot
```

로그인 기록의 트리 보기(재부팅별로 묶음)

```sh
x last --tree
```

사용자 로그인 기록만 표시(재부팅 제외)

```sh
x last --login
```

## 사용법

```sh
x last
```