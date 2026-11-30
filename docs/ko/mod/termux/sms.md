---
url: /ko/mod/termux/sms.md
---
# x termux sms

모바일 SMS 관리.

## 예시

문자 메시지 보내기

```sh
x termux sms send -n <telephone number> <content>
```

SMS 내용을 읽고 나열

```sh
x termux sms ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | 문자 메시지를 보냅니다. |
| [x termux sms ls](#x-termux-sms-ls) | SMS 내용을 읽고 나열(기본적으로 fzf 로 보기 좋게 표시). |


### x termux sms send

문자 메시지를 보냅니다.


- **사용법**:

```sh
x termux sms send <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | SMS 내용. |


### x termux sms ls

SMS 내용을 읽고 나열(기본적으로 fzf 로 보기 좋게 표시).


- **사용법**:

```sh
x termux sms ls
```