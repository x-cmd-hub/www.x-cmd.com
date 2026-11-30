---
url: /ko/mod/codex/skill.md
---
# x codex skill

사용자 수준 Codex에서 skill 메커니즘을 관리합니다

## 예시

anthropics의 docx skill을 전역 사용자 환경에서 활성화합니다

```sh
x codex skill use anthropics/docx
```

anthropics의 docx skill을 전역 사용자 환경에서 비활성화합니다

```sh
x codex skill unuse anthropics/docx
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | 지정된 Skill의 인덱스 정보를 표시합니다 |
| [x codex skill ll](#x-codex-skill-ll) | 추가할 수 있는 skill 템플릿 목록을 표시합니다 |
| [x codex skill ls](#x-codex-skill-ls) | 활성화된 skill 목록 |
| [x codex skill add](#x-codex-skill-add) | 사용자 또는 프로젝트에 skill을 추가합니다 |
| [x codex skill rm](#x-codex-skill-rm) | 사용자 또는 프로젝트에서 skill을 제거합니다 |
| [x codex skill use](#x-codex-skill-use) | 지정된 Skill을 전역 사용자 환경에서 활성화합니다 |
| [x codex skill unuse](#x-codex-skill-unuse) | 지정된 Skill을 전역 사용자 환경에서 비활성화합니다 |
| [x codex skill suggest](#x-codex-skill-suggest) | 현재 프로젝트의 컨텍스트 파일을 바탕으로 추천 skill 목록을 생성합니다. |


### x codex skill info

지정된 Skill의 인덱스 정보를 표시합니다


- **사용법**:

```sh
x codex skill info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Skill의 ID를 지정합니다 |


### x codex skill ll

추가할 수 있는 skill 템플릿 목록을 표시합니다


- **사용법**:

```sh
x codex skill ll
```

### x codex skill ls

활성화된 skill 목록


- **사용법**:

```sh
x codex skill ls
```

### x codex skill add

사용자 또는 프로젝트에 skill을 추가합니다


- **사용법**:

```sh
x codex skill add [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 추가할 skill ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--global`, `-g` | 전역 사용자 환경에 skill을 추가합니다 |


### x codex skill rm

사용자 또는 프로젝트에서 skill을 제거합니다


- **사용법**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 제거할 skill ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--global`, `-g` | 전역 사용자 환경에서 skill을 제거합니다 |


### x codex skill use

지정된 Skill을 전역 사용자 환경에서 활성화합니다


- **사용법**:

```sh
x codex skill use <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | skill ID |


### x codex skill unuse

지정된 Skill을 전역 사용자 환경에서 비활성화합니다


- **사용법**:

```sh
x codex skill unuse <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | skill ID |


### x codex skill suggest

현재 프로젝트의 컨텍스트 파일을 바탕으로 추천 skill 목록을 생성합니다.


- **사용법**:

```sh
x codex skill suggest
```