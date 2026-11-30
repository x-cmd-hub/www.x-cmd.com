---
url: /ko/mod/skill/ls.md
---
# x skill ls

현재 프로젝트에서 활성화된 skill 목록 표시


::: tip 프로젝트 디렉터리와 전역 디렉터리를 검색합니다. 범위를 제한하려면 --agent 를 사용하세요.
--skill-dir 을 지정하지 않으면 모든 에이전트(claude, codex, gemini 및 일반)의
:::


## 사용법

```sh
x skill ls [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--agent` |  | AI 에이전트 유형 지정 |
| `--skill-dir` |  | skill 디렉터리 지정 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--id` | skill ID만 출력 |
| `--fzapp` | FZF로 대화형 탐색 및 관리 |
| `--preview` | 사람이 읽기 쉬운 형식으로 표시 |
| `--tsv` | TSV 형식으로 출력 |
| `--csv` | CSV 형식으로 출력 |
