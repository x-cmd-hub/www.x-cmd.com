---
url: /ko/mod/kill.md
---
# x kill

재귀적 프로세스 종료, 포트 기반 종료, 신호 목록 등 기능을 갖춘 개선된 kill 명령

## 예시

TUI를 사용하여 현재 시스템의 사용 가능한 모든 신호 보기

```sh
x kill -l
```

모든 신호를 JSON 형식으로 나열

```sh
x kill -l --json
```

포트 80 및 443에서 대기 중인 모든 프로세스 종료

```sh
x kill byport
```

주의: 프로세스 1234와 모든 하위 프로세스를 재귀적으로 종료

```sh
x kill tree 1234
```

주의: KILL 신호를 사용하여 프로세스 1234를 재귀적으로 종료

```sh
x kill tree -s KILL 1234
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x kill --ls](/ko/mod/kill/--ls.md) | 사용 가능한 신호 목록 표시 |
| [x kill byport](/ko/mod/kill/byport.md) | 포트를 기준으로 프로세스 종료 (현재 80/443 포트만 지원) |
| [x kill byfp](/ko/mod/kill/byfp.md) | 지문 검증 후 프로세스 종료 |
| [x kill tree](/ko/mod/kill/tree.md) | 프로세스와 모든 하위 프로세스를 재귀적으로 종료 |
