---
url: /ko/mod/crush.md
---
# x crush

crush는 Charm 팀이 Go로 만든 AI 지원 도구로, 코드 분석, LSP 통합, 터미널에서의 대화형 상호작용을 통해 개발자를 돕도록 설계되었습니다.

컨텍스트에 맞는 코드 제안과 설명, 통찰을 제공하여 로컬 개발 워크플로를 효율화하는 데 유용한 도구입니다.

프로젝트: https://github.com/charmbracelet/crush


::: tip
x gemini 및 x openai에서 설정한 API 키는 환경 변수 OPENAI_API_KEY 및 GEMINI_API_KEY를 통해 crush에 전달됩니다.
:::


## 예시

대화형 모드로 실행

```sh
x crush
```

디버그 로깅과 함께 실행

```sh
x crush -d
```

지정된 디렉터리에서 디버그 로깅과 함께 실행

```sh
x crush -d -c /path/to/project
```

대화형이 아닌 프롬프트 하나 실행

```sh
x crush run "Explain the use of context in Go"
```

위험 모드로 실행 (모든 권한 자동 승인)

```sh
x crush -y
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x crush init](#x-crush-init) | 대화형 프롬프트로 crush 모듈 설정 초기화 |
| [x crush cfg](#x-crush-cfg) | crush 모듈의 설정 파일 및 환경설정 관리 |
| [x crush cur](#x-crush-cur) | 현재 crush 세션의 기본값 관리 |


### x crush init

대화형 프롬프트로 crush 모듈 설정 초기화


- **사용법**:

```sh
x crush init|--init
```

### x crush cfg

crush 모듈의 설정 파일 및 환경설정 관리



::: info
- proxy: API 요청을 위한 네트워크 프록시 설정
:::


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | 세션의 모든 기본값을 지우고 설정 파일의 기본값으로 되돌리기 |
| [x crush cfg cat](#x-crush-cfg-cat) | 현재 세션의 모든 기본값 표시 |
| [x crush cfg set](#x-crush-cfg-set) | 모듈이 사용하는 현재 crush 세션의 기본값 설정 |


### x crush cfg clear

세션의 모든 기본값을 지우고 설정 파일의 기본값으로 되돌리기


- **사용법**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

현재 세션의 모든 기본값 표시


- **사용법**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

모듈이 사용하는 현재 crush 세션의 기본값 설정


- **사용법**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `proxy=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | 프록시 설정 |


### x crush cfg set proxy=

프록시 설정


- **사용법**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

현재 crush 세션의 기본값 관리



::: info
- proxy: API 요청을 위한 네트워크 프록시 설정
:::


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | 모듈이 사용하는 현재 crush 세션의 기본값 설정 |


### x crush cur set

모듈이 사용하는 현재 crush 세션의 기본값 설정


- **사용법**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `proxy=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | 프록시 설정 |


### x crush cur set proxy=

프록시 설정


- **사용법**:

```sh
x crush cur|--cur set proxy=
```