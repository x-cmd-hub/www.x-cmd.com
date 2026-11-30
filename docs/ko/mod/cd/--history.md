---
url: /ko/mod/cd/--history.md
---
# x cd --history

기록 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cd --history ls](#x-cd-history-ls) | 모든 기록 경로 나열하기 |
| [x cd --history top](#x-cd-history-top) | 지정된 경로를 기록 맨 앞에 추가하기 |
| [x cd --history rm](#x-cd-history-rm) | 기록에서 지정된 경로 삭제하기 |
| [x cd --history head](#x-cd-history-head) | 기록의 처음 몇 줄을 표준 출력으로 인쇄하기 |
| [x cd --history clear](#x-cd-history-clear) | 기록 지우기 |
| [x cd --history trim](#x-cd-history-trim) | 기록을 정리하여 잘못된 경로 항목을 제거하기 |
| [x cd --history which](#x-cd-history-which) | 현재 기록 파일의 위치 가져오기 |


### x cd --history ls

모든 기록 경로 나열하기


- **사용법**:

```sh
x cd --history ls
```

### x cd --history top

지정된 경로를 기록 맨 앞에 추가하기


- **사용법**:

```sh
x cd --history top <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 디렉터리 경로 |


### x cd --history rm

기록에서 지정된 경로 삭제하기


- **사용법**:

```sh
x cd --history rm <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 디렉터리 경로 |


### x cd --history head

기록의 처음 몇 줄을 표준 출력으로 인쇄하기


- **사용법**:

```sh
x cd --history head <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 줄 수 |


### x cd --history clear

기록 지우기


- **사용법**:

```sh
x cd --history clear
```

### x cd --history trim

기록을 정리하여 잘못된 경로 항목을 제거하기


- **사용법**:

```sh
x cd --history trim
```

### x cd --history which

현재 기록 파일의 위치 가져오기


- **사용법**:

```sh
x cd --history which
```