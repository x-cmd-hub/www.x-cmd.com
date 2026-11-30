---
url: /ko/mod/claude/skill.md
---
# x claude skill

Claude Skill 관리

## 예시

사용 가능한 skill 템플릿 목록 보기

```sh
x claude skill ll
```

사용자 및 프로젝트 디렉터리의 Skill 목록 보기

```sh
x claude skill ls
```

anthropics의 docx skill을 현재 프로젝트 환경에 추가

```sh
x claude skill add anthropics/docx
```

전역 사용자 환경에서 anthropics의 docx Skill을 활성화

```sh
x claude skill use anthropics/docx
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | 지정된 Skill의 인덱스 정보 표시 |
| [x claude skill ll](#x-claude-skill-ll) | 사용 가능한 skill 템플릿 목록 보기 |
| [x claude skill ls](#x-claude-skill-ls) | 사용자 및 프로젝트 범위에서 사용할 수 있는 모든 Skill 나열 |
| [x claude skill add](#x-claude-skill-add) | 사용자 또는 프로젝트에 Skill 추가 |
| [x claude skill rm](#x-claude-skill-rm) | 사용자 또는 프로젝트에서 Skill 제거 |
| [x claude skill use](#x-claude-skill-use) | 지정된 Skill을 전역 사용자 환경에서 활성화합니다 (add --global과 동일) |
| [x claude skill unuse](#x-claude-skill-unuse) | 지정된 Skill을 전역 사용자 환경에서 비활성화합니다 (rm --global과 동일) |
| [x claude skill suggest](#x-claude-skill-suggest) | 현재 프로젝트 컨텍스트 파일을 바탕으로 추천 Skill 목록 생성 |


### x claude skill info

지정된 Skill의 인덱스 정보 표시


- **사용법**:

```sh
x claude skill info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Skill의 ID 지정 |


### x claude skill ll

사용 가능한 skill 템플릿 목록 보기


- **사용법**:

```sh
x claude skill ll
```

### x claude skill ls

사용자 및 프로젝트 범위에서 사용할 수 있는 모든 Skill 나열


- **사용법**:

```sh
x claude skill ls
```

### x claude skill add

사용자 또는 프로젝트에 Skill 추가


- **사용법**:

```sh
x claude skill add [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 추가할 Skill ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--global`, `-g` | Skill을 전역 사용자 환경에 추가 |


### x claude skill rm

사용자 또는 프로젝트에서 Skill 제거


- **사용법**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 제거할 Skill ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--global`, `-g` | 전역 사용자 환경에서 skill 제거 |


### x claude skill use

지정된 Skill을 전역 사용자 환경에서 활성화합니다 (add --global과 동일)


- **사용법**:

```sh
x claude skill use <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 추가할 Skill ID |


### x claude skill unuse

지정된 Skill을 전역 사용자 환경에서 비활성화합니다 (rm --global과 동일)


- **사용법**:

```sh
x claude skill unuse <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 제거할 Skill ID |


### x claude skill suggest

현재 프로젝트 컨텍스트 파일을 바탕으로 추천 Skill 목록 생성


- **사용법**:

```sh
x claude skill suggest
```