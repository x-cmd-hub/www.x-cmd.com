---
url: /ko/mod/buse/cfg.md
---
# x buse cfg

buse 모듈의 설정 파일 및 기본 설정 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | 세션의 모든 기본값을 지우고 설정 파일의 기본값으로 되돌리기 |
| [x buse cfg cat](#x-buse-cfg-cat) | 현재 세션의 모든 기본값 표시 |
| [x buse cfg set](#x-buse-cfg-set) | 모듈이 사용하는 현재 buse 세션의 기본값 설정 |


### x buse cfg clear

세션의 모든 기본값을 지우고 설정 파일의 기본값으로 되돌리기


- **사용법**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

현재 세션의 모든 기본값 표시


- **사용법**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

모듈이 사용하는 현재 buse 세션의 기본값 설정


- **사용법**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | 사용할 모델 |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | 브라우저 헤드리스 모드 활성화 또는 비활성화 |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | MCP 서버 모드 활성화 또는 비활성화 |


### x buse cfg set model=

사용할 모델


- **사용법**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

브라우저 헤드리스 모드 활성화 또는 비활성화


- **사용법**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

MCP 서버 모드 활성화 또는 비활성화


- **사용법**:

```sh
x buse cfg|--cfg set mcp=
```