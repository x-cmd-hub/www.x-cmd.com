---
url: /ko/mod/pixi/use.md
---
# x pixi use

사용자 환경의 소프트웨어 패키지를 관리합니다. 기본적으로 `x pixi use add <pkg> [pkg...]` 또는 `pixi global install <pkg> [pkg...]` 실행과 동일합니다.

## 예시

사용자 환경에 jq를 설치합니다. `pixi global install jq`와 동일합니다.

```sh
x pixi use jq
```

사용자 환경에 fish 셸과 jq를 설치합니다. `pixi global install fish jq`와 동일합니다.

```sh
x pixi use fish jq
```

사용자 환경에서 소프트웨어 패키지를 제거하는 것. `pixi global uninstall` 명령을 실행하는 것과 같습니다

```sh
x pixi use rm jq
```

## 사용법

```sh
x pixi use [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | 사용자 환경에 패키지를 설치합니다. `pixi global install`과 동일합니다. |
| [x pixi use ls](#x-pixi-use-ls) | 사용자 환경에 설치된 모든 Pixi 패키지를 나열합니다. `pixi global ls`와 동일합니다. |
| [x pixi use rm](#x-pixi-use-rm) | 사용자 환경에서 소프트웨어 패키지를 제거하는 것. `pixi global uninstall` 명령을 실행하는 것과 같습니다 |


### x pixi use add

사용자 환경에 패키지를 설치합니다. `pixi global install`과 동일합니다.


- **사용법**:

```sh
x pixi use add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |


### x pixi use ls

사용자 환경에 설치된 모든 Pixi 패키지를 나열합니다. `pixi global ls`와 동일합니다.


- **사용법**:

```sh
x pixi use ls
```

### x pixi use rm

사용자 환경에서 소프트웨어 패키지를 제거하는 것. `pixi global uninstall` 명령을 실행하는 것과 같습니다


- **사용법**:

```sh
x pixi use rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |
