---
url: /ko/start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## 개요

[PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4)은 Microsoft의 크로스 플랫폼 명령줄 인터페이스이자 스크립팅 언어 환경입니다. 처음에는 시스템 관리를 위해 설계됐지만 이제는 Windows, macOS, Linux를 지원하는 범용 도구로 확장됐습니다. 이 문서는 Windows 플랫폼에서 PowerShell에 x-cmd를 통합하는 방법을 설명합니다.

## x-cmd 설치하기

현재 `PowerShell`에서 x-cmd를 쓰려면 `Git-Bash`를 통해 호출해야 합니다. 시스템에 Git Bash가 설치돼 있고 Git Bash 환경에 x-cmd가 제대로 설치돼 있는지 확인하세요.

::::ol
:::li 방법 1: 한 줄 설치 (권장)
아래 PowerShell 명령어를 실행하면 x-cmd가 자동으로 다운로드, 설치, 설정됩니다:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

이 명령어는 필요한 경우 Git Bash와 x-cmd를 자동으로 다운로드하고, `x pwsh --setup`을 실행해 설정을 마무리합니다.
:::

:::li 방법 2: Git Bash로 수동 설정
Git Bash에서 실행하세요:

```bash
x pwsh --setup
```
:::
::::

:::info 중요: PowerShell 실행 정책
PowerShell의 기본 실행 정책은 Restricted일 수 있는데, 이 경우 어떤 스크립트(설정 파일 포함)도 실행할 수 없어 x-cmd가 정상 동작하지 않습니다.

`Get-ExecutionPolicy -List`로 현재 실행 정책을 확인하세요. `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`로 실행 정책을 설정해 신뢰할 수 있는 소스의 스크립트가 실행되도록 하는 것을 권장합니다.

자세한 내용은 [PowerShell 실행 정책](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4)과 [Set-ExecutionPolicy 문서](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4)를 참고하세요.
:::

## 테마 커스터마이징

[x-cmd theme](/ko/mod/theme.md)은 POSIX shell만 지원하지만, [Oh My Posh](https://ohmyposh.dev/)와 [starship](https://starship.rs)을 통해 PowerShell에서도 멋진 시각 효과를 만들 수 있습니다:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd의 [ohmyposh](/ko/mod/ohmyposh.md), [starship](/ko/mod/starship.md) 모듈은 테마 미리보기와 통일된 제어 명령어를 제공합니다. 설치하고 활성화하면 PowerShell이 시작할 때 테마가 자동으로 불러와져 추가 설정이 필요 없습니다.

## `x pwsh --setup`이 하는 일

`x pwsh --setup`은 PowerShell profile에 다음 내용을 추가합니다:

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # boot up x-cmd.
```

이 코드는 PowerShell이 시작할 때 `_index.ps1` 파일을 자동으로 불러옵니다. 자세한 내용은 [`x pwsh setup` 코드](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4)와 [x-cmd 소스](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1)를 참고하세요.

:::info
`Set-ExecutionPolicy Bypass -Scope Process`는 현재 프로세스의 권한 수준을 `Bypass`로 설정해 스크립트가 매끄럽게 실행되도록 합니다.
:::

## 자주 묻는 질문

:::details 설정 팁 {open}
다른 도구(fzf, asdf 등)를 x-cmd로 설치했다면, 그 도구의 요구사항에 맞춰 profile 파일에 추가 설정이 필요할 수 있습니다. 사용자 설정 코드를 x-cmd 시작 코드 **뒤에** 두는 것을 권장합니다.
:::

:::details @ 명령어 사용하기 {open}
PowerShell에서 `@`의 특별한 의미 때문에 x-cmd의 일부 명령어(`@gpt`, `@gemini` 등)는 PowerShell 환경에서 `a:gpt`, `a:gemini`로 바뀝니다.
:::

궁금한 점이 있으면 [x-cmd 소스 저장소](https://github.com/x-cmd/x-cmd)에서 편하게 [피드백을 보내 주세요](/ko/start/community.md).
