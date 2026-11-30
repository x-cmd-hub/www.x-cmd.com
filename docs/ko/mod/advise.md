---
url: /ko/mod/advise.md
---
# x advise

advise jso를 통해 현재 명령의 제안(완성, 도움말 ...)을 제공합니다


::: tip
대화형 터미널(zsh &gt; 5.0 또는 bash)에서는 Tab 키로 완성 정보를 얻을 수 있습니다
:::

::: tip `___X_CMD_ADVISE_DISABLE` 변수를 1로 설정하면 advise 명령 완성 기능이 비활성화됩니다.
`___X_CMD_ADVISE_WITHOUT_DESC` 변수를 1로 설정하면 자동 완성 중에 설명 정보를 표시하지 않도록 제어합니다

`___X_CMD_LANG` 변수는 자동 완성에서 표시할 언어(zh 또는 en)를 제어합니다
:::

::: tip
`___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` 변수가 1로 설정된 경우, NON-POSIX SHELL 환경(elv, fish, nu, onsh, tcsh)에서 x-cmd를 설정하면 advise 인젝션이 활성화됩니다.
:::


## 예시

예제: advise 사양 문서 보기 (AI 빠른 시작)

```sh
x advise spec
```

예제: 로드된 advise jso 파일 목록 보기

```sh
x advise ls
```

예제: tldr의 advise jso 내용 보기

```sh
x advise cat tldr
```

예제: 명령의 완성 설정을 불러오기

```sh
x advise init tldr tldr/advise.jso
```

예제: 모든 완성 패키지 업데이트

```sh
x advise man update all
```

예제: 외부 완성 도구로 Carapace 사용

```sh
x advise addon use carapace
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x advise ls](/ko/mod/advise/ls.md) | 사용 가능한 모든 advise jso 파일 표시 |
| [x advise rm](/ko/mod/advise/rm.md) | 지정된 로드된 advise jso 파일을 삭제합니다. 비어 있으면 기본적으로 모두 삭제합니다 |
| [x advise which](/ko/mod/advise/which.md) | 로드된 advise jso 파일에 해당하는 경로를 반환합니다 |
| [x advise cat](/ko/mod/advise/cat.md) | 지정된 advise jso 파일을 표시합니다. |
| [x advise init](/ko/mod/advise/init.md) | advise jso 파일을 사용하여 명령 완성을 불러오기 |
| [x advise addon](/ko/mod/advise/addon.md) | 명령 완성에 외부 도구를 사용할지 선택합니다 |
| [x advise spec](/ko/mod/advise/spec.md) | advise 사양 문서 표시 |
| [x advise man](/ko/mod/advise/man.md) | x-cmd/advise 및 bash/zsh-completion의 advise jso 파일 관리 |
| [x advise autoload](/ko/mod/advise/autoload.md) | x-cmd 명령 완성의 자동 로드 모드 관리 |
