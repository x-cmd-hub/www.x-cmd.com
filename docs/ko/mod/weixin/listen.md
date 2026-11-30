---
url: /ko/mod/weixin/listen.md
---
# x weixin listen

WeChat 메시지 롱 폴링

## 예시

메시지 수신 대기 시작

```sh
x weixin listen poll
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | 새 메시지 롱 폴링 |


### x weixin listen poll

새 메시지 롱 폴링


- **사용법**:

```sh
x weixin listen poll [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 폴링 시간 초과(밀리초) |
