---
url: /ko/mod/ohmyposh/use.md
---
# x ohmyposh use

지정한 테마를 전역으로 적용


::: warning
이전 버전의 fish(3.7 미만일 수 있음)에서 oh-my-posh 설정 파일 코드에 문제가 있을 수 있습니다
:::


## 예시

montys 테마를 전역으로 사용

```sh
x ohmyposh use montys
```

VSCode 터미널 환경에서 half-life 테마를 전역으로 사용하도록 설정

```sh
x ohmyposh use --vscode half-life
```

사용자 지정 구성 테마를 전역으로 사용

```sh
x ohmyposh use <custom file path>
```

PowerShell 환경에서 'montys' 테마를 사용하도록 설정

```sh
x ohmyposh use --shell powershell montys
```

## 사용법

```sh
x ohmyposh use
```