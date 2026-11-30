---
url: /ko/mod/rg.md
---
# x rg

rg(ripgrep)는 grep과 유사한 현대적인 검색 도구로, 현재 디렉터리에서 정규식 패턴과 일치하는 줄을 재귀적으로 검색할 수 있습니다.

`x rg`는 rg 명령을 기반으로 하며 rg 사용 경험을 향상하기 위해 설계된 확장 모듈입니다. 구체적인 개선 사항은 다음과 같습니다:
1. rg 명령 설치 단순화: 현재 환경에 rg 명령이 없으면 `x rg`는 사용자 환경에 영향을 주지 않는 방식으로 x-cmd pkg 시스템을 통해 rg를 다운로드하고 설치합니다.
2. `--fzfapp` 명령 제공: fzf를 통해 rg 명령을 대화형으로 사용하는 방법을 제공합니다.


::: tip 대화형 모드에서의 단축키:
`alt-a`: 일치하는 모든 항목 선택

`alt-d`: 선택된 모든 항목 선택 해제

`ctrl-/`: 미리보기 창 숨기기/표시

`ctrl-o`: 선택한 항목을 편집기로 편집

`ctrl-t`: Ripgrep 및 Fzf 검색 모드 전환
:::


## 예시

fzf를 사용하여 현재 디렉터리에서 rg에 대한 대화형 APP 검색을 제공합니다

```sh
x rg
```

fzf를 사용하여 `x ascii` 명령의 결과를 처리하는 rg용 대화형 APP을 제공합니다.

```sh
x ascii | x rg
```

fzf를 사용하여 지정된 디렉터리 또는 파일을 rg로 대화형 APP 검색합니다

```sh
x rg --fzfapp ~/.x-cmd.root
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x rg --fzfapp](/ko/mod/rg/--fzfapp.md) | fzf를 사용하여 rg에 대화형 APP을 제공합니다 |
| [x rg --cmd](/ko/mod/rg/--cmd.md) | rg 명령을 직접 실행 |
