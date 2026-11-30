---
url: /ko/mod/font/cookbook-1.md
---

# `x font` -- 폰트 설치와 터미널 꾸미기

터미널에 글자가 깨져서 나오거나 Powerline 심볼, 각종 프로그래밍 아이콘을 쓰고 싶다는 질문을 자주 받습니다. 같은 문제로 고민 중이라면 `x font` 모듈이 그 답입니다.

`x font` 모듈은 [Nerd Fonts](https://www.nerdfonts.com/)와 [Noto Fonts](https://fonts.google.com/noto)를 빠르고 편리하게 설치할 수 있게 해 줍니다. 이 모듈은 주로 다음 핵심 문제들을 해결합니다:

::::ul
:::li 자동 설치
사용자가 필요한 상황에 맞춰 `brew`, `apt`, 직접 다운로드 방식 중 자동으로 판단하고 전역에 폰트를 설치하도록 돕습니다
:::

:::li 중국 지역 최적화
중국에 있는 사용자를 위해 설치 방법과 다운로드 소스를 최적화해, 네트워크 문제로 막히지 않고 폰트를 매끄럽게 내려받고 설치할 수 있게 했습니다
:::

:::li 터미널 꾸미기
많은 아이콘 글리프를 담은 Nerd Fonts를 설치하면, 터미널과 TUI 소프트웨어(Neovim, tmux, lazygit 등), 그리고 여러 가지 프롬프트(Oh My Posh, Starship 등)가 각종 아이콘과 심볼을 제대로 표시해, "두부 블록"과 깨진 글자에서 벗어나게 됩니다
:::
::::

## 깨진 글자와 작별하고, 아름다운 터미널을 만나다

요즘 개발 환경에서 보기 좋고 강력한 터미널은 효율과 기분을 함께 끌어올립니다. 많은 인기가 있는 터미널 도구, plugin, 테마(Oh My Posh, Starship, Neovim plugin, Powerline 등)는 각종 아이콘과 심볼, 리규러를 표시하기 위해 특정 폰트에 의존합니다. 터미널 폰트가 제대로 설정되지 않았다면 이런 일이 벌어집니다:

::::ul
:::li 글자가 깨지거나 "두부 블록"이 보임
특정 문자를 표시할 수 없어 네모나 물음표로 보입니다
:::

:::li 아이콘이 빠짐
프롬프트나 도구에서 예쁜 아이콘이 표시되지 않습니다
:::

:::li 타이포그래피가 어색함
코드의 리규러가 적용되지 않아 코드를 읽는 데 지장이 생깁니다
:::
::::

`x font`는 바로 이 문제들을 해결하기 위해 태어났습니다.

## Nerd Fonts란?

![nerd-fonts](/ko/image/mod/font.1_1.webp)

[Nerd Fonts](https://www.nerdfonts.com/)는 인기가 많은 프로그래밍 폰트(Fira Code, JetBrains Mono, Hack, Cascadia Code 등)와 다수의 아이콘 글리프를 하나로 합친 프로젝트입니다. 이 아이콘 글리프는 다음을 포함한 여러 인기 아이콘 라이브러리에서 왔습니다:

- **Font Awesome**
- **Devicons**
- **Octicons**
- **Powerline Symbols**
- **Material Design Icons**
- ...그 외에 더 많은 것들!

Nerd Fonts를 설치하면 터미널에서 이런 풍부한 아이콘을 표시할 수 있어, 명령줄 인터페이스가 훨씬 직관적이고 보기 좋아집니다.

## Noto Fonts란?

[Noto Fonts](https://fonts.google.com/noto)는 Google이 개발한 폰트 시리즈로, 세계의 모든 언어를 지원해 "두부 블록"(폰트가 특정 문자를 지원하지 않을 때 나타나는 네모)을 없애는 것을 목표로 합니다. 그중 **Noto Color Emoji** 폰트는 터미널에서 풀 컬러 에모지를 제대로 표시하는 데 결정적입니다. 특히 중국어, 일본어, 한국어 같은 문자가 포함된 텍스트를 다룰 때 중요합니다.

## `x font` 명령어 상세

`x font` 모듈은 폰트 설치 과정을 단순하게 만드는 것을 목표로 합니다. 내부가 `brew`인지 `apt`인지 신경 쓰지 않아도 되고, 직접 내려받아 압축을 풀 필요도 없습니다.

### TLDR (빠른 시작)

`fzf` 인터랙티브 TUI를 켜서 폰트를 선택하고 내려받습니다

```sh
x font i
```

터미널 사용 환경과 흔히 쓰는 TUI 소프트웨어를 꾸미는 데 필요한 아이콘과 리규러를 고려하면 **Fira Code Nerd Font**를 권장합니다.

```sh
x font install nerd/FiraCode
# 또는
x font nerd installl FiraCode
```

### 핵심 하위 명령어

::::ul
:::li 폰트 설치 (`install` / `i`)
`x font`에서 가장 자주 쓰는 명령어로, 지정한 Nerd Font를 설치합니다.
```bash
x font install nerd/<font_name>
# 예시:
x font i nerd/FiraCode         # Fira Code Nerd Font 설치 (권장)
x font i nerd/CascadiaCode     # CaskaydiaCove Nerd Font 설치
x font i nerd/JetbrainsMono    # JetBrains Mono Nerd Font 설치
x font i nerd/CascadiaCode     # Cascadia Code Nerd Font 설치
```
`x font`는 운영체제를 자동으로 파악해 다운로드 소스를 고르고, 알맞은 시스템 디렉터리에 설치한 뒤 `fc-cache`로 폰트 디렉터리 캐시를 갱신합니다
:::

:::li Nerd Fonts 목록 (`nerd ls`)
설치 가능한 Nerd Fonts가 무엇인지 확실하지 않다면 이 명령어로 지원 목록을 확인할 수 있습니다.
```bash
x font nerd
## 또는
x font nerd ls
```
이 명령을 실행하면 모든 Nerd Fonts가 나열되고, `fzf` 인터랙티브 TUI가 열려 폰트 정보를 미리 보면서 내려받을 폰트를 고를 수 있습니다
:::

:::li 도움말 (`-h` / `--help`)
명령어를 잊거나 더 많은 옵션을 보고 싶을 때 언제나 쓸 수 있는 도움말 명령어입니다.
```bash
x font -h
```
:::
::::

::: warning
시스템에 폰트를 설치한 뒤에는, 해당 터미널과 편집기에 폰트를 적용해야 합니다. 편집기마다 설정 방법이 다릅니다.
:::

## 참고 사항

시스템에 폰트를 설치한 뒤에는 <u>해당 터미널과 편집기에 폰트를 적용해야 합니다</u>. 편집기마다 설정 방법이 다릅니다. 여러 방법을 모아 두었으니 [다음 장](/ko/mod/font/cookbook-2.md)을 확인하세요.

## 자주 묻는 질문과 문제 해결

::::ul
:::li 글자가 깨지거나 "두부 블록"이 보임
**원인:** 가장 흔한 이유는 터미널 에뮬레이터가 Nerd Fonts를 쓰도록 설정되지 않았거나, 설치된 폰트가 Nerd Fonts 버전이 아닌 것입니다.
**해결:** `x font`로 Nerd Fonts를 설치하고, 위 단계대로 터미널 에뮬레이터를 올바르게 설정해, 이름이 "Nerd Fonts"로 끝나는 폰트를 선택했는지 확인하세요.
:::

:::li 아이콘이 표시되지 않음
**원인:** 위와 마찬가지로 터미널이 Nerd Fonts를 쓰도록 설정되지 않았거나, 사용 중인 도구(Oh My Posh 등)에 설정된 아이콘 세트가 설치한 Nerd Fonts와 완전히 맞지 않을 수 있습니다.
**해결:** 터미널 폰트 설정이 올바른지 확인하세요. 문제가 계속되면 도구 설정을 살펴보아, 사용하는 아이콘 세트가 Nerd Fonts에 포함되어 있는지 확인하세요.
:::

:::li 네트워크 문제로 다운로드 실패
**원인:** `x font`는 중국 지역 네트워크에 최적화되어 있지만, 가끔 네트워크가 요동칠 수 있습니다.
**해결:** `x font install` 명령을 다시 실행해 보세요. 그래도 문제가 있으면 네트워크 연결을 확인하거나, [Nerd Fonts 공식 웹사이트](https://www.nerdfonts.com/font-downloads)에서 폰트 파일을 직접 내려받아 설치해 보세요.
:::
::::

## 추천 폰트

::::ul
:::li Fira Code Nerd Font
**추천 이유:** 가독성이 뛰어나고, 리규러(`->`가 화살표로 표시되는 것 같은)가 보기 좋고, 커뮤니티 지원과 사용 사례가 풍부합니다. 많은 개발자가 선호하는 프로그래밍 폰트입니다.
`x font nerd install FiraCode`
:::

:::li CaskaydiaCove Nerd Font
**추천 이유:** [Cascadia Code](https://github.com/microsoft/cascadia-code)는 Microsoft가 개발자를 위해 특별히 설계한 고정폭 프로그래밍 폰트로, Windows Terminal의 기본 폰트이기도 하며 가독성과 심미성이 모두 뛰어납니다. Caskaydia Cove는 Nerd Fonts 프로젝트가 다시 패키징한 버전으로, 다수의 프로그래밍 심볼과 아이콘을 추가로 담고 있습니다.
`x font nerd install CascadiaCode`
:::

:::li JetBrains Mono Nerd Font
**추천 이유:** 개발자를 위해 특별히 설계되었으며, 독특한 글리프 모양과 훌륭한 가독성을 갖췄고, 리규러도 지원합니다. 인기가 아주 많은 선택지입니다.
`x font nerd install JetbrainsMono`
:::

:::li NotoSansM Nerd Font
**추천 이유:** 터미널에서 풀 컬러 에모지를 제대로 표시하도록 보장해, 흑백으로 나오거나 빠지는 에모지를 피할 수 있습니다.
`x font nerd install Noto`
:::
::::

## 요약

`x font` 모듈은 Nerd Fonts와 Noto Fonts의 설치 과정을 크게 단순화합니다. 특히 중국에 있는 사용자가 겪는 네트워크 다운로드의 불편을 해결해 줍니다. 간단한 명령 몇 개로 터미널에 새로운 활력을 불어넣고, 깨진 글자와 빠진 아이콘에서 벗어나, 진짜 아름답고 효율적인 개발 환경을 누릴 수 있습니다.

이제부터는 터미널이 보기에도 즐거워지도록 해 보세요!
