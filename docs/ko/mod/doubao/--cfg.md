---
url: /ko/mod/doubao/--cfg.md
---
# x doubao --cfg

apikey, model 등 설정 항목 관리

## 예시

기본 모델을 doubao-seed-evolving로 설정

```sh
x doubao --cfg model="doubao-seed-evolving"
```

doubao 모듈의 현재 설정 출력

```sh
x doubao --cfg cat
```

## 사용법

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | 현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | 세션의 현재 값을 모두 나열 |


### x doubao --cfg clear

현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

세션의 현재 값을 모두 나열


- **사용법**:

```sh
x doubao --cfg cat
```