---
url: /ko/start/installation.md
---

# 설치 가이드

이 가이드는 여러 shell 환경과 운영체제에서 x-cmd를 설치하고, 업데이트하고, 제거하는 방법을 다룹니다.

x-cmd는 POSIX Shell 호환 문법으로 개발한 명령줄 라이브러리이자 툴박스로, 유연성과 가벼운 동작을 주요 목표로 설계됐습니다. 시스템에 미치는 영향을 최소화하기 위해 x-cmd 코어 런타임은 미리 설치된 시스템 명령어에만 의존하고 사용자 디렉터리 안에서만 동작하므로, 설치와 대부분의 사용 사례에 root 권한이 필요하지 않습니다.

시스템과 shell마다 차이가 있습니다. 사용자 피드백과 지원 덕분에 x-cmd는 이런 차이에 대한 해법을 제공합니다.

설치에 성공한 뒤 [시작하기 가이드](/ko/start/get-started.md)를 읽어 보세요 ~ 이 가이드는 자동 완성, 테마 커스터마이징, 모듈 관리, 패키지 관리를 포함해 x-cmd의 핵심 기능을 빠르게 익히게 도와 줍니다.

## POSIX Shell 설치 스크립트 사용하기

가장 편리한 설치 방법은 공식 x-cmd 설치 스크립트를 쓰는 것입니다. 스크립트는 [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html)에 있습니다.

이 스크립트는 POSIX Shell 호환 문법으로 작성됐습니다. `curl`이나 `wget`로 받아 **bash, zsh, dash, ash**에서 바로 실행하면 됩니다.

::::ul
:::li `curl` 명령어로 설치
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li `wget` 명령어로 설치
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.en.json,/start/install-cmd-wget.en.json"
   btn="curl,wget"
   name="curl,wget"
   desc="curl 명령어로 설치,wget 명령어로 설치"
   size="large"
/>

## Fish, Elvish, Nushell, Xonsh, Tcsh에 설치하기

설치 스크립트가 POSIX shell 문법을 쓰기 때문에, 비POSIX shell 환경에서는 바로 실행할 수 없습니다. 아래 명령어를 사용하세요:

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

설치 후 shell이 시작될 때 x-cmd를 자동으로 불러오게 하려면 `x <shell-name> --setup` 명령어로 설정하세요:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

주제 문서:
- [fish](/ko/start/fish.md)
- [elvish](/ko/start/elvish.md)
- [nushell](/ko/start/nushell.md)
- [xonsh](/ko/start/xonsh.md)
- [tcsh](/ko/start/tcsh.md)

## Windows와 PowerShell에 설치하기

더블클릭하면 설치가 실행되는 [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) 배치 스크립트를 제공합니다.

또는 PowerShell에서 직접 호출할 수도 있습니다:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- 자세한 문서: [Windows 설치](/ko/start/windows.md), [PowerShell 주제](/ko/start/powershell.md)

## 시스템 패키지 매니저로 설치하기

### Homebrew (macOS & Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

x-cmd는 [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core)의 공식 구성원으로, Homebrew 메인테이너가 macOS와 Linux용 사전 빌드 bottle을 제공합니다. 로컬 컴파일이 필요 없습니다.

::::ol
:::li 설치 명령어 실행
```sh
brew install x-cmd
```
:::
:::li 설치에 성공하면 현재 사용자 환경에서 활성화 <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

x-cmd는 [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644)를 통해 공식 Debian 저장소에 들어가기로 신청했습니다. 시간을 내어 검토하고 조언을 준 [Benj. Mako Hill](https://mako.cc/)(Debian 개발자)께 특별히 감사드립니다.

신청은 아직 진행 중이며, 현재 상황은 이렇습니다:

1. 정책에 맞는 `.deb` 패키지를 만들어 검토자가 접근할 수 있는 곳에 올립니다. 이 단계는 끝났고, 산출물은 [GitHub Releases](https://github.com/x-cmd/x-cmd/releases)에 있습니다.

2. GPG 서명과 `Release` 메타데이터를 갖춘 공식 APT 저장소를 세웁니다. [`x-cmd/deb`](https://github.com/x-cmd/deb) 뼈대는 갖춰졌고, GPG 서명을 추가하는 중입니다.

Debian 패키징 절차에 익숙하시다면 검토, 테스트, 또는 Sponsor 추천을 도와주시면 됩니다 — [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644)에 답글만 달아 주세요. **x-cmd가 주류 배포판에 들어가도록 돕는 모든 개발자에게 감사드립니다.**

x-cmd deb 패키지의 사용법과 패키징에 대한 자세한 내용은 [x-cmd.com/deb](https://x-cmd.com/deb/)를 참고하세요.

#### 공식 APT 저장소 (권장)

x-cmd는 [`https://www.x-cmd.com/deb/`](https://github.com/x-cmd/deb)에 공식 APT 저장소를 운영합니다. 패키지는 아키텍처 독립(`Architecture: all`)이므로 amd64, arm64, armhf, i386을 자동으로 지원합니다:

::::ol
:::li 저장소 추가
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li 업데이트 및 설치
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::

#### .deb 직접 다운로드

저장소 추가가 번거로우면 GitHub Releases에서 `.deb`를 직접 받으세요:

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

설치에 성공한 뒤 활성화:

```sh
x-cmd
```

### RPM (Fedora)

x-cmd는 [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807)을 통해 공식 Fedora 저장소에 들어가기로 신청했습니다. 시간을 내어 검토하고 조언을 준 Artur Frenszek-Iwicki(Fedora 패키저)께 특별히 감사드립니다.

신청은 아직 진행 중이며, 현재 상황은 이렇습니다:

1. 정책에 맞는 `.rpm` 패키지를 여러 차례 검토를 거쳐 만들고 있습니다. 가장 최근 제출 버전은 v0.10.10입니다.

2. 공식 승인 전까지, Fedora 공식 [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd)를 통해 현재 빌드를 받을 수 있습니다. Fedora 44 / CentOS Stream 10 / Fedora rawhide를 지원합니다.

Fedora 패키징에 익숙하시다면 검토를 도와주시거나 Sponsor를 추천해 주세요 — [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807)에 답글을 남겨 주세요. **x-cmd가 주류 배포판에 들어가도록 돕는 모든 개발자에게 감사드립니다.**

x-cmd RPM 패키지의 사용법과 패키징에 대한 자세한 내용은 [x-cmd.com/rpm](https://x-cmd.com/rpm/)를 참고하세요.

#### COPR로 설치 (권장)

COPR은 Fedora의 공식 서드파티 빌드·배포 서비스로, Fedora 인프라가 자동으로 서명해 주기 때문에 별도의 신뢰 설정이 필요 없습니다:

::::ol
:::li COPR 저장소 활성화
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li x-cmd 설치
```sh
sudo dnf install x-cmd
```
:::
::::

설치에 성공한 뒤 활성화:

```sh
x-cmd
```


### APK (Alpine)

x-cmd는 [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548)을 통해 공식 Alpine 저장소에 들어가기로 신청했습니다. 시간을 내어 검토하고 조언을 준 [@qaqland](https://gitlab.alpinelinux.org/qaqland)와 [@Sertonix](https://gitlab.alpinelinux.org/Sertonix)께 특별히 감사드립니다.

신청은 아직 진행 중이며, 현재 상황은 이렇습니다:

1. 정책에 맞는 `APKBUILD`를 만들고 CI 빌드 검사를 통과합니다.

2. GPG 서명을 갖춘 공식 apk 저장소를 세웁니다. [`x-cmd/apk`](https://github.com/x-cmd/apk) 뼈대는 갖춰졌고, 서명을 추가하는 중입니다.

Alpine 패키징에 익숙하시다면 검토를 도와주시거나 Sponsor를 추천해 주세요 — [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548)에 답글을 남겨 주세요. **x-cmd가 주류 배포판에 들어가도록 돕는 모든 개발자에게 감사드립니다.**

#### 공식 apk 저장소 (권장)

x-cmd는 [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk)에 공식 apk 저장소를 운영하며, 아키텍처 독립 패키지 하나로 제공합니다:

::::ol
:::li 저장소 추가
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li 업데이트 및 설치
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
아직 저장소가 GPG 서명되지 않아 설치 시 `--allow-untrusted`가 필요합니다. 서명이 활성화되면 이 옵션은 제거할 수 있습니다.
:::

설치에 성공한 뒤 활성화:

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

x-cmd는 현재 [AUR](https://aur.archlinux.org/packages/x-cmd)에 올라가 있고, x-cmd 팀이 직접 관리합니다. 장기 목표는 공식 Arch 저장소에 들어가서 `pacman`으로 바로 설치할 수 있게 하는 것이며, 이를 위해서는 이를 후원해 줄 Trusted User나 Developer가 필요합니다.

현재 상황은 이렇습니다:

1. AUR 패키지는 적극적으로 관리되며, x-cmd 릴리스와 동기화를 유지합니다.

2. Arch 커뮤니티가 AUR 패키지를 공식 저장소로 올릴 만큼 성숙하다고 판단하는 근거는 두 가지로 요약됩니다: AUR 투표 수(보통 10표 이상이면 TU/Dev의 관심이 붙습니다)와 TU/Dev가 후원을 자원할 의향이 있는가입니다. 둘 다 리뷰를 쓸 필요 없이 가볍게 할 수 있습니다.

이미 x-cmd를 설치하셨다면 [AUR 페이지](https://aur.archlinux.org/packages/x-cmd)에서 투표를 남겨 주세요. Arch TU나 Developer를 아시면 x-cmd를 추천해 주세요. **x-cmd가 주류 배포판에 들어가도록 돕는 모든 개발자에게 감사드립니다.**

::::ol
:::li 설치 명령어 실행
```sh
sudo yay -S x-cmd
# 또는
sudo paru -S x-cmd
```
:::
:::li 설치에 성공하면 현재 사용자 환경에서 활성화 <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## 다른 설치 방법

::::ul
:::li Docker 컨테이너
`curl`이나 `wget`이 미리 설치돼 있지 않은 최소 Linux 컨테이너 환경에서는 아래를 쓸 수 있습니다:

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- 참고: [Docker 모듈 문서](/ko/mod/docker.md)
:::

:::li SSH 원격 설치
x-cmd 올인원 설치 패키지를 scp로 원격 서버의 사용자 디렉터리로 전달하고, 압축 풀기와 자동 설정을 실행합니다.

- 참고: [Air-Gap 설치](/ko/start/airgap.md)
:::
::::

## 다른 시스템 패키지 매니저

| 패키지 매니저 | 상태 | 추적 |
|---------|------|------|
| apt | 검토 중 | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | 검토 중 | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | 검토 중 | [Arch AUR 페이지](https://aur.archlinux.org/packages/x-cmd) |
| dnf | 검토 중 | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## 자주 묻는 질문

### Q: 어떻게 x-cmd를 업데이트하나요?

`x upgrade`를 실행하세요:

```bash
x upgrade
```

또는 설치 스크립트를 다시 실행합니다:

```bash
eval "$(curl https://get.x-cmd.com)"
```

업그레이드 과정은 이전 버전의 x-cmd를 지우지 않으며, 열려 있는 다른 shell 환경에도 영향을 주지 않습니다. [업그레이드 문서](/ko/start/upgrade.md)를 참고하세요.


### Q: 어떻게 x-cmd를 제거하나요?
아래를 실행하세요:

```bash
x uninstall self
```

이러면 `~/.x-cmd.root` 디렉터리가 지워지고, shell 설정 파일(예: `~/.bashrc`)에서 x-cmd 로딩 명령어가 정리됩니다.

제거하기 전에 실행 중인 프로세스가 x-cmd를 호출하고 있지 않도록 확인하세요. [제거 문서](/ko/start/uninstall.md)를 참고하세요.
