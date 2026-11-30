---
url: /ko/mod/zhipu/--cfg.md
---
# x zhipu --cfg

apikey, model 등 설정 항목 관리

## 사용법

```sh
x zhipu --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x zhipu --cfg clear](#x-zhipu-cfg-clear) | 현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x zhipu --cfg cat](#x-zhipu-cfg-cat) | 세션의 모든 현재 값 나열 |


### x zhipu --cfg clear

현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x zhipu --cfg clear
```

### x zhipu --cfg cat

세션의 모든 현재 값 나열


- **사용법**:

```sh
x zhipu --cfg cat
```