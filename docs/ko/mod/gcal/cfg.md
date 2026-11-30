---
url: /ko/mod/gcal/cfg.md
---
# x gcal cfg

구성 파일과 환경 설정(국가 코드, 달력 유형 등)을 관리한다

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | 현재 세션에서 설정한 모든 기본값을 지우고 구성 레코드의 기본값으로 되돌린다 |
| [x gcal cfg cat](#x-gcal-cfg-cat) | 현재 세션의 모든 값을 나열한다 |
| [x gcal cfg set](#x-gcal-cfg-set) | 국가 코드와 달력 유형을 포함하여 현재 세션의 기본값을 설정한다 |


### x gcal cfg clear

현재 세션에서 설정한 모든 기본값을 지우고 구성 레코드의 기본값으로 되돌린다


- **사용법**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

현재 세션의 모든 값을 나열한다


- **사용법**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

국가 코드와 달력 유형을 포함하여 현재 세션의 기본값을 설정한다


- **사용법**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | 휴일 달력의 기본 국가 코드 |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | 달력 형식 유형 |


### x gcal cfg set cc=

휴일 달력의 기본 국가 코드


- **사용법**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

달력 형식 유형


- **사용법**:

```sh
x gcal cfg|--cfg set type=
```