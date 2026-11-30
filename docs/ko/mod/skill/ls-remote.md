---
url: /ko/mod/skill/ls-remote.md
---
# x skill ls-remote

원격 저장소에서 사용 가능한 모든 skill 목록 표시


::: tip 데이터 소스: x-cmd 모듈(x-mod/*), awesome skill 목록, GitHub 저장소(--github).
데이터는 7일마다 자동 갱신됩니다. 강제 갱신하려면 'x skill update' 를 사용하세요.
:::


## 예시

예시: 모든 skill을 TSV 형식으로 목록 표시

```sh
x skill lr --tsv
```

예시: GitHub 저장소에서 skill 목록 표시

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## 사용법

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--csv` | CSV 형식으로 출력 |
| `--tsv` | TSV 형식으로 출력 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | GitHub 저장소에서 skill 목록 표시 |


### x skill ls-remote --github

GitHub 저장소에서 skill 목록 표시


- **사용법**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | GitHub 저장소 URL |
