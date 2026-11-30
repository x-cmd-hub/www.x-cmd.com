---
url: /ko/mod/lms/--cfg.md
---
# x lms --cfg

설정 관리

## 사용법

```sh
x lms --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` &#124; `maxtoken=` &#124; `temperature=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x lms --cfg clear](#x-lms-cfg-clear) | 현재 세션에서 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌리기 |
| [x lms --cfg cat](#x-lms-cfg-cat) | 세션의 현재 값을 모두 나열 |


### x lms --cfg clear

현재 세션에서 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌리기


- **사용법**:

```sh
x lms --cfg clear
```

### x lms --cfg cat

세션의 현재 값을 모두 나열


- **사용법**:

```sh
x lms --cfg cat
```