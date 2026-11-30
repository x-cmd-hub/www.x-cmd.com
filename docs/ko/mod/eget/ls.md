---
url: /ko/mod/eget/ls.md
---
# x eget ls

인자가 없으면 x install 데이터베이스에서 eget 으로 설치 가능한 모든 패키지를 나열하고, 저장소를 주면 해당 릴리스나 특정 릴리스의 산출물을 나열한다


::: tip 인자 없이 `x eget ls` 를 호출하면 x install TSV 에서 rule 열에 `/eget` 이 들어 있는 행만 걸러내어 3열 TSV(NAME / REPO / DESCRIPTION)를 출력한다.
목록은 크고(약 800개) 파이프 친화적이다: `x eget ls | grep ripgrep`, `x eget ls | head`, `x eget ls | fzf`.
:::


## 예시

eget 으로 설치 가능한 모든 패키지 나열 (x install 기준)

```sh
x eget ls
```

키워드로 필터링

```sh
x eget ls | grep ripgrep
```

저장소의 모든 릴리스 나열

```sh
x eget ls BurntSushi/ripgrep
```

특정 릴리스의 산출물 나열

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

GitLab 릴리스 나열

```sh
x eget ls gl:owner/repo
```

## 사용법

```sh
x eget ls [FLAGS] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 (user/repo 또는 짧은 이름 gh:/gl:/cb:) |
| `#2` | 릴리스 태그 (생략하면 모든 릴리스 나열) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--forge` | forge 지정 |
| `--limit` | 나열할 릴리스 최대 개수 (기본 20) |
| `--no-ccmd` | 캐시를 건너뛰고 API 요청을 강제로 새로 수행 |
