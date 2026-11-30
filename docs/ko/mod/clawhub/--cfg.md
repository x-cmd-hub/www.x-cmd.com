---
url: /ko/mod/clawhub/--cfg.md
---
# x clawhub --cfg

설정 항목 관리 (보기/설정/삭제)

## 예시

clawhub 모듈의 현재 설정을 출력합니다

```sh
x clawhub --cfg cat
```

메인 사이트로 되돌립니다 (미러 동기화가 지연될 때 유용)

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## 사용법

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | 현재 세션에서 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | 세션의 현재 값을 모두 나열합니다 |


### x clawhub --cfg clear

현재 세션에서 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

세션의 현재 값을 모두 나열합니다


- **사용법**:

```sh
x clawhub --cfg cat
```