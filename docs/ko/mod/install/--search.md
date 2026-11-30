---
url: /ko/mod/install/--search.md
---
# x install --search

[실험 기능] 여러 패키지 소스와 스킬 플랫폼에서 소프트웨어와 스킬 검색

## 예시

모든 소스에서 "ppt"와 일치하는 소프트웨어와 스킬 검색

```sh
x install --search ppt
```

패키지 소스에서만 PDF 관련 소프트웨어 검색

```sh
x install --search --package pdf
```

스킬 플랫폼에서만 PPT 관련 스킬 검색

```sh
x install --search --skill ppt
```

검색하고 결과를 JSON 형식으로 출력

```sh
x install --search --json ppt
```

## 사용법

```sh
x install --search [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 검색 키워드 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--package` | 패키지 소스에서만 검색(apt, brew, pixi, npm 등) |
| `--skill` | 스킬 플랫폼에서만 검색(skills.sh, clawhub.ai 등) |
| `--json` | JSON 형식으로 출력(AI 에이전트용) |
| `--tsv` | TSV 형식으로 출력 |
| `--csv` | CSV 형식으로 출력 |
