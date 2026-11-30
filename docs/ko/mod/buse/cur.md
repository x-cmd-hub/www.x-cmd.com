---
url: /ko/mod/buse/cur.md
---
# x buse cur

현재 buse 세션의 기본값 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x buse cur set](#x-buse-cur-set) | 모듈이 사용하는 현재 buse 세션의 기본값 설정 |


### x buse cur set

모듈이 사용하는 현재 buse 세션의 기본값 설정


- **사용법**:

```sh
x buse cur|--cur set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x buse cur set model=](#x-buse-cur-set-model) | 사용할 모델 |
| [x buse cur set headless=](#x-buse-cur-set-headless) | 브라우저 헤드리스 모드 활성화 또는 비활성화 |
| [x buse cur set mcp=](#x-buse-cur-set-mcp) | MCP 서버 모드 활성화 또는 비활성화 |


### x buse cur set model=

사용할 모델


- **사용법**:

```sh
x buse cur|--cur set model=
```

### x buse cur set headless=

브라우저 헤드리스 모드 활성화 또는 비활성화


- **사용법**:

```sh
x buse cur|--cur set headless=
```

### x buse cur set mcp=

MCP 서버 모드 활성화 또는 비활성화


- **사용법**:

```sh
x buse cur|--cur set mcp=
```