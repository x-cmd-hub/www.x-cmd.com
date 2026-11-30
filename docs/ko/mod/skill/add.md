---
url: /ko/mod/skill/add.md
---
# x skill add

현재 프로젝트에 skill 추가(기본적으로 .agents/skills/와 .claude/skills/ 양쪽에 설치)


::: tip 기본적으로 .agents/skills/ 와 .claude/skills/ 양쪽에 설치됩니다.
특정 에이전트의 디렉터리로 제한하려면 --agent 를 사용하세요.
:::

::: tip clawhub/ 접두사가 붙은 skill을 추가하면 시스템이 네트워크 환경에 따라 자동으로 데이터 소스를 선택합니다.
중국 사용자는 접근성을 위해 ByteDance/Volcano Engine 미러(cn.clawhub-mirror.com)를 사용합니다.

국제 사용자는 OpenCLAW 공식 플랫폼(clawhub.ai)을 사용합니다.

참조: https://cn.clawhub-mirror.com/about 또는 https://clawhub.ai/about
:::


## 예시

예시: pptx skill 추가(기본적으로 .agents/skills/와 .claude/skills/ 양쪽에 설치)

```sh
x skill add anthropics/pptx
```

예시: claude-code 에이전트에만 pptx skill 추가

```sh
x skill add anthropics/pptx --agent claude
```

예시: Clawhub에서 self-improving-agent skill 추가

```sh
x skill add clawhub/self-improving-agent
```

예시: GitHub 저장소에서 여러 skill 추가

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

예시: GitHub에서 skill 추가, 캐시 건너뛰기

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## 사용법

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | Skill 소스(skills 또는 GitHub URL) |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--skill-dir` |  | skill 디렉터리 지정 |
| `--agent`, `-a` |  | AI 에이전트 유형 지정(해당 에이전트 디렉터리에만 설치) |
| `--skill`, `-s` |  | 추가할 skill 이름 지정 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--project`, `-p` | 프로젝트 범위에 설치 |
| `--global`, `-g` | 전역 범위에 설치 |
| `--no-cache` | 캐시 건너뛰고 강제 재다운로드 |
