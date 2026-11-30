---
url: /ko/mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - 터미널 꾸미기

## 터미널 테마 인터랙티브 미리보기

`x ohmyposh`는 [oh-my-posh](https://ohmyposh.dev)를 위해 설계된 강화 모듈입니다. 다음 명령을 실행하면 여러 터미널 테마를 미리 볼 수 있는 인터랙티브 앱이 열립니다.

```sh
x ohmyposh
```

![x ohmyposh](/ko/image/mod/ohmyposh.1_1.webp)

::: tip
인터랙티브 앱에서 왼쪽은 테마 이름을, 오른쪽은 테마 효과 스타일을 보여 줍니다. 사용자가 선택하고 Enter 키를 누르면 지정한 터미널 테마를 사용할 수 있습니다
:::

## 현재 사용 중인 테마 보기

다음 명령으로 현재 사용 중인 터미널 테마를 볼 수 있습니다:
```sh
x ohmyposh current
```

![x ohmyposh current](/ko/image/mod/ohmyposh.1_2.webp)

## 테마 설정하기

`x ohmyposh` 모듈에는 `120+`개의 내장 터미널 테마가 있습니다. `x ohmyposh ls` 명령어로 사용 가능한 모든 테마를 볼 수 있습니다.

터미널 테마를 바꾸고 싶다면 `x ohmyposh use` 명령어로 전역 환경에 새 테마를 적용하면 됩니다:

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## 환경별로 다른 테마 쓰기

`x ohmyposh`는 환경별로 서로 다른 터미널 테마를 지정할 수 있어, 환경을 구분하기 편리합니다.

```sh
# VSCode 터미널 환경에서 half-life 테마를 사용하도록 설정
x ohmyposh use --vscode half-life

# Windows Terminal 환경에서 blueish 테마를 사용하도록 설정
x ohmyposh use --windows blueish
```

Shell 환경별로도 서로 다른 테마를 설정할 수 있습니다.
```sh
# PowerShell 환경에서 'montys' 테마를 사용하도록 설정
x ohmyposh use --shell powershell montys

# Fish Shell 환경에서 'half-life' 테마를 사용하도록 설정
x ohmyposh use --shell fish half-life
```

## 터미널 테마 커스텀하기

`x ohmyposh` 모듈은 사용자 정의 터미널 테마를 지원합니다. 사용자가 직접 테마를 만들고 `x ohmyposh use` 명령어로 적용할 수 있습니다.

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
x ohmyposh는 JSON 형식의 커스텀 테마 파일을 지원합니다
:::

---
[More] ohmyposh 모듈에 대해 더 알고 싶다면 x-cmd 공식 웹사이트를 방문하세요 - x-cmd.com/mod/ohmyposh
