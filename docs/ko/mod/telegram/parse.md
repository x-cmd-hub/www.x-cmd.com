---
url: /ko/mod/telegram/parse.md
---
# x telegram parse

Telegram 메시지를 파싱하고 미디어 파일을 자동 다운로드

## 예시

채팅 -967810017의 1~10번째 줄 메시지 기록 파싱

```sh
x telegram parse -967810017 1:10
```

채팅 -967810017의 5번째 줄부터 메시지 기록 파싱

```sh
x telegram parse -967810017 5
```

## 사용법

```sh
x telegram parse <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | Telegram 채팅 ID 또는 채널 ID |
| `#2` | 메시지 행 번호 범위(start:end 또는 start 형식) |
