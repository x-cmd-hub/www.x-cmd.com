---
url: /ko/mod/mac/re.md
---
# x mac re

Apple Reminders를 관리하는 CLI


::: tip
처음 실행할 때 권한 문제가 발생하면 [시스템 설정] &gt; [개인정보 보호 및 보안] &gt; [자동화]로 이동하여 터미널 앱(Terminal, iTerm, x, Alfred 등)이 알림 앱에 접근하도록 허용하세요.
:::


## 예시

2025년 6월 25일 18:00에 "Buy milk"라는 알림 추가

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

"Buy milk"라는 알림을 완료로 표시

```sh
x mac re comp "Buy milk"
```

알림 "Buy milk"를 "Buy milk,egg"(으)로 업데이트하고 시간을 2025년 6월 25일 19:00으로 변경

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

모든 알림 나열

```sh
x mac re ls
```

"Buy milk"라는 알림의 자세한 정보 가져오기

```sh
x mac re get "Buy milk"
```

"Buy milk"라는 알림 삭제

```sh
x mac re rm "Buy milk"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac re ls](#x-mac-re-ls) | 모든 알림 목록 표시 |
| [x mac re add](#x-mac-re-add) | 새 알림 추가 |
| [x mac re comp](#x-mac-re-comp) | 지정된 알림을 완료로 표시 |
| [x mac re rm](#x-mac-re-rm) | 지정된 알림 삭제 |
| [x mac re update](#x-mac-re-update) | 알림의 제목 또는 시간 업데이트 |
| [x mac re get](#x-mac-re-get) | 지정된 알림의 상세 정보 가져오기 |


### x mac re ls

모든 알림 목록 표시


- **사용법**:

```sh
x mac re ls
```

### x mac re add

새 알림 추가


- **예시**:

"Buy milk"라는 제목의 알림을 2025년 6월 25일 오후 6시 00분에 추가

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

- **사용법**:

```sh
x mac re add <#1> <#2> <#3>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 제목 |
| `#2` | 날짜 (예: 2025-06-24) |
| `#3` | 시간 (예: 09:30) |


### x mac re comp

지정된 알림을 완료로 표시


- **예시**:

"Buy milk"라는 제목의 알림을 완료로 표시

```sh
x mac re comp "Buy milk"
```

- **사용법**:

```sh
x mac re comp|complete <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 제목 |


### x mac re rm

지정된 알림 삭제


- **예시**:

"Buy milk"라는 제목의 알림 삭제

```sh
x mac re rm "Buy milk"
```

- **사용법**:

```sh
x mac re rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 제목 |


### x mac re update

알림의 제목 또는 시간 업데이트


- **예시**:

"Buy milk" 알림을 "Buy milk,egg"(으)로 수정하고 시간을 2025년 6월 25일 오후 7시 00분으로 변경

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

- **사용법**:

```sh
x mac re update <#1> <#2> <#3>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 기존 알림 제목 |
| `#2` | 새 알림 제목 |
| `#3` | 날짜 및 시간 (예: 2025-06-24 20:30) |


### x mac re get

지정된 알림의 상세 정보 가져오기


- **예시**:

"Buy milk"라는 이름의 알림에 대한 상세 정보 검색

```sh
x mac re get "Buy milk"
```

- **사용법**:

```sh
x mac re get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 제목 |
