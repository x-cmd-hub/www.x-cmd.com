---
url: /ko/mod/hn/cfg.md
---
# x hn cfg

데이터 저장 시간, 데이터 위치, 프록시 등 설정 항목을 관리합니다

## 사용법

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | 현재 세션에서 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x hn cfg cat](#x-hn-cfg-cat) | 세션의 현재 값을 모두 나열 |


### x hn cfg clear

현재 세션에서 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x hn cfg clear
```

### x hn cfg cat

세션의 현재 값을 모두 나열


- **사용법**:

```sh
x hn cfg cat
```