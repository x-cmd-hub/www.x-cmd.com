---
url: /ko/mod/qywx/listen.md
---
# x qywx listen

WebSocket 장기 연결을 통해 WXwork 메시지를 수신 대기합니다

## 예시

수신 대기를 시작합니다 (stdout으로 출력)

```sh
x qywx listen
```

메시지를 JSON 형식으로 출력합니다

```sh
x qywx listen --json
```

수신 대기를 시작하고 메시지를 파일에 저장합니다

```sh
x qywx listen --fp
```

## 사용법

```sh
x qywx listen [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--fp` | 수신한 메시지를 데이터 파일에 저장합니다 |
| `--json` | JSON 형식으로 출력 |
