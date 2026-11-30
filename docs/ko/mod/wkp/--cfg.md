---
url: /ko/mod/wkp/--cfg.md
---
# x wkp --cfg

프록시, API 엔드포인트 등 설정 항목 관리


::: info
- proxy: API 요청을 위한 네트워크 프록시 설정
- endpoint: API 요청을 위한 엔드포인트 설정 (필수 아님)
:::


## 사용법

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | 현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌리기 |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | 세션의 모든 현재 값 가져오기 |


### x wkp --cfg clear

현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌리기


- **사용법**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

세션의 모든 현재 값 가져오기


- **사용법**:

```sh
x wkp --cfg cat
```