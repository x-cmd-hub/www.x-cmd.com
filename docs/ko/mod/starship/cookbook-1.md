---
url: /ko/mod/starship/cookbook-1.md
---

# x starship - 터미널을 보기 좋게 꾸미기

## 인터랙티브 터미널 테마 미리보기

`x starship`은 [starship](https://starship.rs)을 위해 설계된 확장 모듈입니다. 다음 명령어만 실행하면 여러 터미널 테마를 미리 볼 수 있는 인터랙티브 APP 이 열립니다.

```sh
x starship
```

![x starship](/ko/image/mod/starship.1_1.webp)

::: tip
인터랙티브 APP 에서 왼쪽은 테마 이름, 오른쪽은 테마 적용 결과가 보입니다. Enter 로 선택하면 해당 터미널 테마를 사용할 수 있습니다
:::

## 현재 사용 중인 테마 보기

다음 명령어로 현재 사용 중인 터미널 테마를 확인할 수 있습니다:

```sh
x starship current
```

![x starship current](/ko/image/mod/starship.1_2.webp)

## 테마 설정하기

`x starship` 모듈에는 여러 가지 내장 터미널 테마가 있습니다. `x starship ls` 명령어로 쓸 수 있는 모든 테마를 볼 수 있습니다.

터미널 테마를 바꾸고 싶다면 `x starship use` 명령어로 전역 환경에 새 테마를 적용하면 됩니다:

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## 환경별로 다른 테마 사용하기

`x starship`은 터미널 환경별로 서로 다른 테마를 지정할 수 있어, 사용자가 환경을 구분하기 쉽게 해 줍니다.

```sh
# VSCode 터미널 환경에 jetpack 테마 설정
x starship use --vscode jetpack

# Windows Terminal 환경에 pastel-powerline 테마 설정
x starship use --windows pastel-powerline
```

Shell 환경별로도 서로 다른 테마를 설정할 수 있습니다.

```sh
# PowerShell 환경에 'pastel-powerline' 테마 설정
x starship use --shell powershell pastel-powerline

# Fish Shell 환경에 'jetpack' 테마 설정
x starship use --shell fish jetpack
```

## 터미널 테마 커스텀하기

`x starship` 모듈은 사용자가 직접 만든 터미널 테마를 지원합니다. 사용자는 자신만의 터미널 테마를 만들어 `x starship use` 명령어로 적용할 수 있습니다.

```sh
x starship use /path/to/my-theme.json
```

::: info
x starship 은 JSON 형식의 커스텀 테마 파일을 지원합니다
:::

---
[More] starship 모듈에 대한 자세한 내용은 x-cmd 공식 웹사이트 - x-cmd.com/mod/starship 에서 확인하세요
