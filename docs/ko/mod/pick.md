---
url: /ko/mod/pick.md
---
# x pick

터미널에서 옵션 기반 대화형 선택 목록 만들기


::: tip
zsh 환경에서는 `___X_CMD_PICK_SHBIN_CODE` 를 통해 로드 함수 명령을 지정해야 할 때가 있습니다
:::


## 예시

파일 정보를 수집하고 집계된 내용을 바탕으로 터미널에 대화형 선택 목록 생성

```sh
stat `ls | x pick`
```

"$___X_CMD_ROOT_MOD" 파일 디렉터리의 내용을 나열하고 나열된 내용을 바탕으로 터미널에 대화형 선택 목록 생성

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

나열된 내용을 바탕으로 터미널에 대화형 선택 목록을 만들고 최대 두 항목까지 선택할 수 있습니다. [Tab] 키로 선택 또는 선택 해제

```sh
ls | x pick --limit 2
```

나열된 내용의 열을 기준으로 두 열로 표시되는 대화형 선택 목록을 터미널에 생성

```sh
ls | x pick --col 2
```

___X_CMD_PICK_DATA 변수의 데이터 목록 가져오기

```sh
___X_CMD_PICK_DATA="$(ls)"; x pick
```

## 사용법

```sh
x pick
```