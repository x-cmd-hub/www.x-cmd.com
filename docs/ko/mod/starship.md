---
url: /ko/mod/starship.md
---
# x starship

Starship은 모든 셸에서 사용할 수 있는 미니멀하고 매우 빠르며 무한히 사용자 정의할 수 있는 프롬프트입니다!

시작하는 방법에 대한 자세한 안내는 https://starship.rs 의 문서를 참고하세요.



starship 모듈은 Starship을 위해 설계된 확장 모듈로, 한 번의 명령으로 테마를 쉽게 전환할 수 있습니다.

이 모듈은 명령줄에서 다양한 테마를 직접 미리 볼 수 있는 테마 미리보기 기능도 제공하여 테마 선택과 변경 과정을 간소화합니다.


::: tip
이 모듈의 try/untry 기능은 현재 bash 및 zsh 환경에서만 사용할 수 있습니다.
:::

::: tip
starship 모듈의 테마를 사용하면 현재 환경의 STARSHIP_CONFIG 변수를 덮어씁니다
:::


## 예시

`x starship fz` 명령을 호출하여 starship 테마를 대화형으로 미리 봅니다

```sh
x starship
```

'gruvbox-rainbow' 테마를 전역으로 사용

```sh
x starship use gruvbox-rainbow
```

사용자 정의 설정 테마를 전역으로 사용

```sh
x starship use path/to/custom.toml
```

전역으로 적용된 테마 해제

```sh
x starship unuse
```

현재 셸에서 'pastel-powerline' 테마를 사용해 봅니다

```sh
x starship try pastel-powerline
```

현재 사용 중인 테마 설정 보기

```sh
x starship current
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x starship ls](/ko/mod/starship/ls.md) | 모든 테마 나열하기 |
| [x starship fz](/ko/mod/starship/fz.md) | 모든 테마의 미리보기를 보여주는 대화형 목록 |
| [x starship which](/ko/mod/starship/which.md) | 지정한 테마의 설정 파일 경로를 가져오기 |
| [x starship update](/ko/mod/starship/update.md) | 모든 테마 설정 및 미리보기 파일 업데이트 |
| [x starship use](/ko/mod/starship/use.md) | 지정한 테마를 전역으로 적용 |
| [x starship unuse](/ko/mod/starship/unuse.md) | 전역으로 적용된 테마 해제 |
| [x starship try](/ko/mod/starship/try.md) | 현재 셸에서 지정한 테마를 사용해 봅니다 |
| [x starship untry](/ko/mod/starship/untry.md) | 현재 셸에서 시도 중인 테마를 취소 |
| [x starship current](/ko/mod/starship/current.md) | 현재 사용 중인 프롬프트 테마 표시 |
| [x starship feature](/ko/mod/starship/feature.md) | 현재 테마의 기능 관리 |
| [x starship --](/ko/mod/starship/--.md) | starship의 기본 명령 사용 |
