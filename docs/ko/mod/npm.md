---
url: /ko/mod/npm.md
---
# x npm

Node 패키지 관리자


::: info 'npm' 하위 명령과 옵션을 확장합니다.
공식 웹사이트: https://docs.npmjs.com

자세한 내용은 `x npm help` 를 참고하세요.
:::


## 사용법

```sh
x npm [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `npm` 명령과 옵션을 확장합니다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | DuckDuckGo로 npm 관련 정보 검색 |
| [x npm ddgoai](#x-npm-ddgoai) | DuckDuckGo와 AI 모듈을 사용해 npm 관련 콘텐츠 목록을 요약 |
| [x npm install](#x-npm-install) | npm 패키지와 의존성 설치 |


### x npm ddgo

DuckDuckGo로 npm 관련 정보 검색


- **예시**:

changelog 생성용 npm 패키지 검색

```sh
x npm : gen changelong package
```

- **사용법**:

```sh
x npm ddgo|: <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 검색 키워드 |


### x npm ddgoai

DuckDuckGo와 AI 모듈을 사용해 npm 관련 콘텐츠 목록을 요약


- **예시**:

ddgo 및 ai 모듈을 사용해 npm git hooks 도구에 관한 콘텐츠 목록을 요약

```sh
x npm :: git hooks tool
```

- **사용법**:

```sh
x npm ddgoai|:: <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 키워드 |


### x npm install

npm 패키지와 의존성 설치


- **사용법**:

```sh
x npm install|i [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--nv` | npm 의존성 대화형 선택 활성화 |
