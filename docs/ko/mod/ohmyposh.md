---
url: /ko/mod/ohmyposh.md
---
# x ohmyposh

oh-my-posh는 프롬프트를 렌더링하는 크로스 플랫폼 도구입니다.

어디에 있든 동일한 설정을 사용하여 일관된 경험을 제공할 수 있습니다.

시작하는 방법에 대한 자세한 안내는 https://ohmyposh.dev 의 문서를 참고하세요.



ohmyposh 모듈은 oh-my-posh를 위한 강력한 확장 기능으로, 테마 커스터마이징을 간단하게 만듭니다. 테마 리소스 팩을 다운로드할 수 있어 서로 다른 스타일 간 전환이 쉬워집니다.

이 모듈에는 편리한 테마 미리보기 기능도 있어, 명령줄에서 다양한 테마를 바로 미리 볼 수 있습니다. 덕분에 테마 선택과 변경이 훨씬 매끄러워집니다.


::: tip
이 모듈의 try/untry 기능은 현재 bash 및 zsh 환경에서만 호환됩니다.
:::

::: tip
ohmyposh 모듈의 테마를 사용하면 현재 환경의 POSH_THEME 변수를 덮어씁니다
:::

::: tip
1_shell 테마는 xonsh와 호환되지 않습니다. 자세한 내용은 github.com/JanDeDobbeleer/oh-my-posh/issues/6282 에서 확인하세요.
:::


## 예시

`x ohmyposh fz` 명령을 호출해 oh-my-posh 테마를 대화형으로 미리 봅니다

```sh
x ohmyposh
```

montys 테마를 전역으로 사용

```sh
x ohmyposh use montys
```

사용자 지정 구성 테마를 전역으로 사용

```sh
x ohmyposh use <custom file path>
```

현재 전역으로 적용 중인 테마를 해제

```sh
x ohmyposh unuse
```

현재 셸에서 agnoster 테마를 사용해 보세요

```sh
x ohmyposh try agnoster
```

현재 사용 중인 테마 설정을 봅니다

```sh
x ohmyposh current
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ohmyposh ls](/ko/mod/ohmyposh/ls.md) | 모든 테마 나열하기 |
| [x ohmyposh fz](/ko/mod/ohmyposh/fz.md) | 모든 테마의 미리보기를 보여주는 대화형 목록 |
| [x ohmyposh which](/ko/mod/ohmyposh/which.md) | 지정한 테마의 설정 파일 경로 가져오기 |
| [x ohmyposh update](/ko/mod/ohmyposh/update.md) | 모든 테마 설정 및 미리보기 파일 업데이트 |
| [x ohmyposh use](/ko/mod/ohmyposh/use.md) | 지정한 테마를 전역으로 적용 |
| [x ohmyposh unuse](/ko/mod/ohmyposh/unuse.md) | 전역으로 적용된 테마 해제 |
| [x ohmyposh try](/ko/mod/ohmyposh/try.md) | 현재 셸에서 지정한 테마를 사용해 보세요 |
| [x ohmyposh untry](/ko/mod/ohmyposh/untry.md) | 현재 셸에서 시도 중인 테마를 취소합니다 |
| [x ohmyposh current](/ko/mod/ohmyposh/current.md) | 현재 사용 중인 프롬프트 테마 표시 |
| [x ohmyposh feature](/ko/mod/ohmyposh/feature.md) | 현재 테마의 feature 관리 |
| [x ohmyposh --](/ko/mod/ohmyposh/--.md) | oh-my-posh의 네이티브 명령 사용 |
