---
url: /ko/mod/tldr.md
---
# x tldr

내용은 [tldr-pages](https://github.com/tldr-pages/tldr) 프로젝트에서 가져옵니다. 도움말 문서와는 다릅니다. 이 모듈이 제공하는 내용은 명령에서 가장 일반적으로 사용되는 사용 예제와 설명입니다.


::: tip
NO_COLOR, ___X_CMD_TLDR_NO_BACKGROUND, ___X_CMD_TLDR_ENABLE_COLOR 변수는 tldr 문서 표시에 영향을 미칩니다
:::

::: tip fzf 앱은 다음 기능 단축키를 지원합니다:
`ctrl-w`: 미리보기 창에서 줄 바꿈 전환

`ctrl-R`: 미리보기 창 레이아웃 변경
:::


## 예시

예시: git 명령의 일반적인 사용법 보기

```sh
x tldr git
```

예시: git checkout 하위 명령 사용법 보기

```sh
x tldr git checkout
```

예시: fzf로 모든 TLDR 문서를 대화형으로 탐색

```sh
x tldr --fz
```

예시: tlfz 단축키로 fzf 브라우저 실행

```sh
x tlfz
```

예시: 선호 언어를 간체 중국어로 설정; 이후 'x tldr git'가 중국어로 표시됩니다

```sh
x tldr --lang zh
```

예시: python TLDR 내용을 직접 표시

```sh
x tldr --cat python
```

예시: tar 명령 문서의 파일 경로 보기

```sh
x tldr --which tar
```

예시: TLDR 문서 리소스 업데이트

```sh
x tldr --update
```

## 사용법

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 명령 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--help`, `-h` | 도움말 표시 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tldr --version](/ko/mod/tldr/--version.md) | tldr의 현재 버전 표시 |
| [x tldr --update](/ko/mod/tldr/--update.md) | tldr 리소스 파일 업데이트 |
| [x tldr --ls](/ko/mod/tldr/--ls.md) | 가능한 모든 명령과 코드 예시 나열 |
| [x tldr --lang](/ko/mod/tldr/--lang.md) | 우선 사용할 언어를 설정하거나 언어 후보를 표시합니다 (기본값은 영어) |
| [x tldr --which](/ko/mod/tldr/--which.md) | 명령에 해당하는 tldr 문서 경로 보기 |
| [x tldr --cat](/ko/mod/tldr/--cat.md) | 명령 또는 프로그래밍 언어의 코드 예제에 대한 tldr 문서 표시 |
| [x tldr --app](/ko/mod/tldr/--app.md) | app으로 명령의 tldr 문서 표시 |
| [x tldr --fz](/ko/mod/tldr/--fz.md) | fzf를 사용해 TLDR 페이지 검색 및 보기 |
