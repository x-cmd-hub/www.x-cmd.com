---
url: /ko/mod/feishu/parse.md
---
# x feishu parse

Feishu 메시지를 파싱하고 미디어 파일을 자동으로 다운로드한다

## 예시

채팅 oc_xxxxx의 1번째 줄부터 10번째 줄까지 메시지 기록을 파싱한다

```sh
x feishu bot parse oc_xxxxx 1:10
```

채팅 oc_xxxxx의 5번째 줄부터의 메시지 기록을 파싱한다

```sh
x feishu bot parse oc_xxxxx 5
```

## 사용법

```sh
x feishu parse <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | Feishu Chat ID 또는 대화 ID |
| `#2` | 메시지 줄 범위. start:end 또는 start 형식 |
