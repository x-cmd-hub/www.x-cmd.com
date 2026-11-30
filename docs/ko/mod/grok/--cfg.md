---
url: /ko/mod/grok/--cfg.md
---
# x grok --cfg

apikey 및 모델 등 설정 항목 관리

## 사용법

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | 현재 세션에서 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x grok --cfg cat](#x-grok-cfg-cat) | 세션의 현재 값 모두 나열 |


### x grok --cfg clear

현재 세션에서 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

세션의 현재 값 모두 나열


- **사용법**:

```sh
x grok --cfg cat
```