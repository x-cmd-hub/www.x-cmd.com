---
url: /ko/start/windows.md
---

# Windows 시스템에서 x-cmd 설치하고 사용하기

🎯 이 문서는 Windows 시스템의 `WSL`, `Git-Bash`, `Cygwin`, `Mingw` 환경에서 `x-cmd`를 설치하고 사용하는 방법을 설명합니다.

## x-cmd 설치하기

:::::ol
::::li 방법 1: shell 스크립트 설치 방식 (명령줄 사용자용)
WSL, Git-Bash(Git-For-Windows), Cygwin, MinGw 환경에 적합합니다. 설치 방식은 [Linux 설치](/ko/start/linux.md)와 같습니다:

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- `x-cmd`는 `WSL1`에서도 동작하지만, `WSL1` 개발은 멈춰 있고 PKG 시스템도 `WSL1`에 맞춰져 있지 않습니다. `WSL2`를 권합니다
- `x-cmd`는 `Git-Bash`용 성능 최적화가 되어 있지만, 메커니즘 특성상 `WSL2`와 비교하면 여전히 성능 차이가 있습니다
:::
::::

::::li 방법 2: `x-cmd.bat` 스크립트 설치 방식 (명령줄 초보자용)
[`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat)은 Windows 사용자를 위해 특별히 만든 배치 스크립트로, 관리자 권한이 필요 없습니다:

1. [`x-cmd.bat` 다운로드](https://get.x-cmd.com/x-cmd.bat)
2. 더블클릭으로 실행하고 설치가 끝날 때까지 기다립니다. 설치가 끝나면 명령줄 인터페이스가 자동으로 열립니다
3. 첫 설치 이후에는 `x-cmd.bat`을 빠른 실행기로 쓸 수 있습니다. 바탕화면에 두는 것을 권합니다

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info Windows SmartScreen 경고에 대해
- Windows SmartScreen은 알 수 없는 출처의 콘텐츠를 차단하는데, 이는 보안 메커니즘입니다
- x-cmd 공식 웹사이트(HTTPS)에서 받은 `x-cmd.bat`의 오픈소스 코드는 [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat)에 있습니다
- 우리는 Windows SmartScreen 인증을 받고 있습니다. 현재는 차단 해제를 위해 수동으로 허용해야 합니다
:::
::::

::::li 방법 3: PowerShell 스크립트 설치 방식 (PowerShell 사용자용)
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

이 스크립트는 `x-cmd.bat`를 자동으로 받아 설치를 실행하고 `x pwsh --setup`까지 설정합니다.

:::warning 실행 정책
- PowerShell 스크립트를 실행하려면 실행 정책을 조정해야 할 수 있습니다:
- 현재 정책 확인: `Get-ExecutionPolicy -List`
- 스크립트 실행이 가능하도록 정책 변경: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- 참고: [PowerShell 실행 정책](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4), [Set-ExecutionPolicy 문서](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## 자주 만나는 설치 문제

### 설치 권한 없음

Windows PowerShell 사용자라면 설치 과정에서 Git for Windows 설치 권한 제한을 만날 수 있습니다:

1. [gitbash 릴리스 페이지](https://github.com/git-for-windows/git/releases/)에서 맞는 아키텍처 설치 패키지(예: Git-${version}-64-bit.tar.bz2)를 받아 압축을 풉니다
2. `bin` 디렉터리의 `bash.exe`를 실행합니다
3. 열린 터미널에서 `eval "$(curl https://get.x-cmd.com)"`을 실행해 설치를 마칩니다

## x-cmd 사용하기

### POSIX Shell에서 (Bash, Zsh)

설치에 성공한 뒤 [시작하기 가이드](/ko/start/get-started.md)를 읽어 보세요 ~ 이 가이드는 x-cmd의 핵심 기능을 빠르게 익히게 도와 줍니다.

### 비POSIX Shell에서 (Fish, Elvish, Nushell, Xonsh)

설치에 성공한 뒤, 대상 shell을 열 때 x-cmd가 자동으로 로드되도록 다음 명령어를 실행하세요:

```bash
x fish --setup
```

이 명령어는 Fish의 설정 파일에 x-cmd를 로드하는 코드 한 줄을 추가합니다.

비POSIX Shell 문서 더 보기:
- [fish](/ko/start/fish.md)
- [elvish](/ko/start/elvish.md)
- [nushell](/ko/start/nushell.md)
- [xonsh](/ko/start/xonsh.md)
- [tcsh](/ko/start/tcsh.md)

## Windows 패키지 매니저 강화

x-cmd는 패키지 매니저 경험을 개선하기 위해 다음 모듈을 제공합니다:

::::ul
:::li [x scoop](/ko/mod/scoop.md)
scoop 커뮤니티가 지원하는 오픈소스 도구 관리자로, 빠른 소프트웨어 검색과 프록시/미러 설정 기능을 제공합니다.
:::
:::li [x choco](/ko/mod/choco.md)
오랜 기간 쓰여 온 Windows용 소프트웨어 도구 관리자입니다.
:::
:::li [x winget](/ko/mod/winget.md)
Microsoft가 공식 제공하는 소프트웨어 도구 관리자로, 빠른 소프트웨어 검색과 프록시/미러 설정 기능을 제공합니다.
:::
::::

## WSL2 사용 경험 개선

### WSL 환경에서 Windows와의 더 나은 연동

- WSL이 감지되면 데스크톱 애플리케이션 동작이 Windows GUI 앱을 사용합니다. `x open <file|url>`, `x browse <file|url>`은 Windows 기본 브라우저를 엽니다
- [pwsh 모듈](/ko/mod/pwsh.md)은 PowerShell을 사용해 호스트 정보 조회와 관리를 구현합니다

### wslx와 wslr 명령어

v0.5.10부터 wsl 사용 경험을 개선하기 위해 `wslx`, `wslr` 명령어와 [wsl 모듈](/ko/mod/wsl.md)을 제공합니다:

```bash
# wsl 환경에서 x ls 실행
wslx ls

# wsl 환경에서 jq 실행, wslr은 wsl 기본 사용자 공간의 binpath를 로드합니다
wslr jq
```

## 자주 묻는 질문

:::details [소프트웨어 설치가 제한된 환경에서 x-cmd 설치하기](#no-installation-permission) {open}
x-cmd 설치 과정에서 git for windows 설치 제한을 만나면 "설치 권한 없음" 절의 해결 방법을 참고하세요.
:::

:::details 왜 x-cmd는 Busybox-For-Windows를 지원하지 않나요? {open}
현재 x-cmd는 **Busybox-For-Windows**에서 직접 실행할 수 없습니다:
- `busybox for windows`는 일부 시스템 파일의 에뮬레이션이 빠져 있습니다
- 호환을 지원하면 내부 설계가 지나치게 복잡해져 엔지니어링 품질이 떨어집니다
- 실제 사용자 상황과 갈수록 높아지는 WSL2 인기를 고려해 이 기술 방향은 당분간 다루지 않습니다
:::

:::details x-cmd의 Windows 최적화 노력 {open}
1. Git-Bash의 성능 문제에도 x-cmd는 테마와 다른 모듈을 조정해 사용자 경험을 보장했습니다
2. WSL2는 거의 완벽한 Linux 경험을 제공하며, x-cmd는 그 위에서 효율적으로 동작합니다
3. Windows 사용자를 위해 [pwsh](/ko/mod/pwsh.md), [scoop](/ko/mod/scoop.md), [winget](/ko/mod/winget.md), [choco](/ko/mod/choco.md) 같은 모듈을 제공합니다
:::
