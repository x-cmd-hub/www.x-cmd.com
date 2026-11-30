---
url: /ko/mod/gcal/cur.md
---
# x gcal cur

현재 세션 기본값 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gcal cur set](#x-gcal-cur-set) | 국가 코드와 달력 유형을 포함하여 현재 세션의 기본값을 설정한다 |


### x gcal cur set

국가 코드와 달력 유형을 포함하여 현재 세션의 기본값을 설정한다


- **사용법**:

```sh
x gcal cur|--cur set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gcal cur set cc=](#x-gcal-cur-set-cc) | 휴일 달력의 기본 국가 코드 |
| [x gcal cur set type=](#x-gcal-cur-set-type) | 달력 형식 유형 |


### x gcal cur set cc=

휴일 달력의 기본 국가 코드


- **사용법**:

```sh
x gcal cur|--cur set cc=
```

### x gcal cur set type=

달력 형식 유형


- **사용법**:

```sh
x gcal cur|--cur set type=
```