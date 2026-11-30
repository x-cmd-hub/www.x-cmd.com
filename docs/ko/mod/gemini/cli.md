---
url: /ko/mod/gemini/cli.md
---
# x gemini cli

Google이 공식 출시한 Gemini CLI 사용


::: tip
Gemini CLI: https://github.com/google-gemini/gemini-cli
:::


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | 사용자 수준 Gemini CLI의 skill 메커니즘 관리 |


### x gemini cli skill

사용자 수준 Gemini CLI의 skill 메커니즘 관리


- **예시**:

전역 사용자 환경에서 anthropics의 docx skill 활성화

```sh
x gemini cli skill use anthropics/docx
```

전역 사용자 환경에서 anthropics의 docx skill 비활성화

```sh
x gemini cli skill unuse anthropics/docx
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | 지정된 Skill의 인덱스 정보 표시 |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | 사용 가능한 skill 템플릿 나열 |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | 활성화된 skill 목록 |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | 사용자 또는 프로젝트에 skill 추가 |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | 사용자 또는 프로젝트에서 skill 제거 |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | 전역 사용자 환경에서 지정된 Skill 활성화 |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | 전역 사용자 환경에서 지정된 Skill 비활성화 |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | 현재 프로젝트 컨텍스트 파일을 기준으로 추천 skill 목록 생성 |


### x gemini cli skill info

지정된 Skill의 인덱스 정보 표시


- **사용법**:

```sh
x gemini cli skill info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Skill의 ID 지정 |


### x gemini cli skill ll

사용 가능한 skill 템플릿 나열


- **사용법**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

활성화된 skill 목록


- **사용법**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

사용자 또는 프로젝트에 skill 추가


- **사용법**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 추가할 Skill ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--global`, `-g` | 전역 사용자 환경에 skill 추가 |


### x gemini cli skill rm

사용자 또는 프로젝트에서 skill 제거


- **사용법**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 제거할 Skill ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--global`, `-g` | 전역 사용자 환경에서 skill 제거 |


### x gemini cli skill use

전역 사용자 환경에서 지정된 Skill 활성화


- **사용법**:

```sh
x gemini cli skill use <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Skill ID |


### x gemini cli skill unuse

전역 사용자 환경에서 지정된 Skill 비활성화


- **사용법**:

```sh
x gemini cli skill unuse <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Skill ID |


### x gemini cli skill suggest

현재 프로젝트 컨텍스트 파일을 기준으로 추천 skill 목록 생성


- **사용법**:

```sh
x gemini cli skill suggest
```