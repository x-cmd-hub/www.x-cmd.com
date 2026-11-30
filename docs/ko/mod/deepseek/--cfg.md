---
url: /ko/mod/deepseek/--cfg.md
---
# x deepseek --cfg

apikey, model 등 설정 항목 관리

## 예시

기본 모델을 deepseek-reasoner 로 설정합니다.

```sh
x deepseek --cfg model="deepseek-reasoner"
```

deepseek 모듈의 현재 설정을 출력합니다.

```sh
x deepseek --cfg cat
```

## 사용법

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | 현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | 세션의 현재 값을 모두 나열 |


### x deepseek --cfg clear

현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

세션의 현재 값을 모두 나열


- **사용법**:

```sh
x deepseek --cfg cat
```