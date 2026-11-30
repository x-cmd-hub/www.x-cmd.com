---
url: /ko/mod/telegram/listen.md
---
# x telegram listen

Telegram 메시지 롱 폴링

## 예시

Telegram 메시지 롱 폴링 리스너 시작

```sh
x telegram listen
```

리스너를 시작하고 메시지를 데이터 파일에 저장

```sh
x telegram listen --fp
```

메시지를 JSON 형식으로 출력

```sh
x telegram listen --json
```

## 사용법

```sh
x telegram listen [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--fp` | 수신한 메시지를 데이터 파일에 저장 |
| `--json` | 메시지를 JSON 형식으로 출력 |
| `--timeout` | 시간 초과(초) |
| `--offset` | 시작 오프셋 |
