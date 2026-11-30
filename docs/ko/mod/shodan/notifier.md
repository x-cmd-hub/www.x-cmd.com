---
url: /ko/mod/shodan/notifier.md
---
# x shodan notifier

알림자 관리

## 예시

대화형 사용자 인터페이스로 알림 수신자 목록 표시

```sh
x shodan notifier ls
```

터미널 사용자 인터페이스로 알림 수신자 목록 표시

```sh
x shodan notifier ll
```

기본 알림 수신자 찾기

```sh
x shodan notifier info default
```

알림 수신자 삭제

```sh
x shodan notifier rm <notifier ID>
```

사용 가능한 모든 연락 방법 목록 표시

```sh
x shodan notifier provider
```

연락 수단으로 이메일을, 설명으로 x-cmd를 사용하고 x-cmd@x-cmd.com 주소로 전송하는 새 알림 수신자를 추가

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | 대화형 사용자 인터페이스로 알림 수신자 목록 표시 |
| [x shodan notifier ll](#x-shodan-notifier-ll) | 터미널 사용자 인터페이스로 알림 수신자 목록 표시 |
| [x shodan notifier info](#x-shodan-notifier-info) | ID를 기준으로 관리 정보를 찾기 |
| [x shodan notifier rm](#x-shodan-notifier-rm) | 알림 수신자 삭제 |
| [x shodan notifier create](#x-shodan-notifier-create) | 알림 수신자 추가 |
| [x shodan notifier edit](#x-shodan-notifier-edit) | 알림 수신자 편집 |
| [x shodan notifier provider](#x-shodan-notifier-provider) | 사용 가능한 모든 연락 방법 목록 표시 |


### x shodan notifier ls

대화형 사용자 인터페이스로 알림 수신자 목록 표시


- **사용법**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

터미널 사용자 인터페이스로 알림 수신자 목록 표시


- **사용법**:

```sh
x shodan notifier ll
```

### x shodan notifier info

ID를 기준으로 관리 정보를 찾기


- **사용법**:

```sh
x shodan notifier info
```

### x shodan notifier rm

알림 수신자 삭제


- **사용법**:

```sh
x shodan notifier rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 수신자 ID |


### x shodan notifier create

알림 수신자 추가


- **사용법**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | 알림 방식 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-d`, `--description` | 설명 |
| `--` | 연락처 주소 |


### x shodan notifier edit

알림 수신자 편집


- **사용법**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

사용 가능한 모든 연락 방법 목록 표시


- **사용법**:

```sh
x shodan notifier provider
```