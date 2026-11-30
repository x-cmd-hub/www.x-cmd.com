---
url: /ko/mod/nu.md
---
# x nu

nushell은 Rust를 기반으로 한 셸로, 더 현대적인 사용자 인터페이스를 제공하고 강력한 데이터 처리 기능을 지원합니다.

이 모듈은 주로 nushell에서 x-cmd 도구 세트를 호출하는 지원을 제공하며, 공식 웹사이트( nushell.sh ) 검색, 설치 없이 사용, LLM을 통한 nushell 명령 생성 등의 기능을 추가합니다.

## 예시

'env.nu' 파일을 수정하여 x-cmd 도구 세트(x 명령, c 명령, @gpt, 쉼표 명령 등)를 nushell 환경에 도입합니다.

```sh
x nu --setup
```

nushell.sh 웹사이트에서 "alias" 관련 콘텐츠를 검색하고 검색 결과를 대화형 테이블 형식으로 표시합니다.

```sh
x nu : alias
```

nushell을 시작합니다. nushell이 로컬에 아직 설치되지 않은 경우 x-cmd pkg 시스템을 통해 자동으로 설치하여 사용합니다(이 과정은 환경 변수나 의존성에 영향을 주지 않습니다).

```sh
x nu
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | nushell 환경에 x-cmd를 주입합니다 |
| [x nu ddgo](#x-nu-ddgo) | DuckDuckGo를 사용하여 nushell 웹사이트에서 관련 정보를 검색합니다 |


### x nu setup

nushell 환경에 x-cmd를 주입합니다


- **사용법**:

```sh
x nu setup|--setup
```

### x nu ddgo

DuckDuckGo를 사용하여 nushell 웹사이트에서 관련 정보를 검색합니다


- **사용법**:

```sh
x nu ddgo|: <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 내용 |
