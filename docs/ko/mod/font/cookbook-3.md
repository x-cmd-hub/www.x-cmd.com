---
url: /ko/mod/font/cookbook-3.md
---

# 시스템 패키지 매니저에서 다루는 폰트

가끔은 x-cmd를 설치하는 것이 편하지 않을 수 있습니다. 그래도 대상 호스트의 기본 패키지 매니저로 폰트를 설치할 수 있습니다.

## brew -- macOS, Linux(Linuxbrew 경유)에 적용

Brew의 폰트 패키지는 보통 `font-`로 시작하며, 대체로 `homebrew/cask-fonts` Cask 저장소 안에 있습니다.

**폰트 검색하기**

사용할 수 있는 모든 폰트 패키지를 찾으려면 다음을 쓰면 됩니다:

```bash
brew search font-
```

`fira-code`처럼 폰트 이름의 일부를 알고 있다면 이렇게도 할 수 있습니다:

```bash
brew search font-fira-code
```

**폰트 설치하기**

Fira Code Nerd Font를 설치하려면:

```bash
brew install font-fira-code-nerd-font
```

Noto Sans CJK를 설치하려면:

```bash
brew install font-noto-sans-cjk
```

Hack Nerd Font를 설치하려면:

```bash
brew install font-hack-nerd-font
```

## apt -- Debian, Ubuntu, Kali 및 유사 배포판에 적용

`apt`는 Debian과 그 파생 배포판(Ubuntu, Kali Linux, Mint 등)의 패키지 매니저입니다. 폰트 패키지는 보통 `fonts-`로 시작합니다.

**패키지 목록 갱신하기**

검색하고 설치하기 전에 로컬 패키지 목록을 갱신하는 것이 좋습니다:

```bash
sudo apt update
```

**폰트 검색하기**

폰트를 찾으려면 `apt search` 명령을 씁니다. 예를 들어 모든 폰트 패키지를 찾으려면:

```bash
apt search fonts-
```

`fira`나 `noto`처럼 특정 폰트를 찾으려면:

```bash
apt search fonts-fira
apt search fonts-noto
```

**폰트 설치하기**

Fira Code 폰트를 설치하려면:

```bash
sudo apt install fonts-firacode
```

Noto CJK 폰트(중국어, 일본어, 한국어 문자를 포함합니다)를 설치하려면:

```bash
sudo apt install fonts-noto-cjk
```

Powerline 폰트(터미널 꾸미기에 자주 쓰입니다)를 설치하려면:

```bash
sudo apt install fonts-powerline
```

**Nerd Fonts 관련 고려사항**

Debian/Ubuntu 공식 저장소에는 최신 Nerd Fonts가 모두 들어 있지 않을 수 있습니다. 다음과 같이 대응해야 할 수도 있습니다:
1. `fonts-hack-ttf`나 `fonts-fira-code` 같은 기본 폰트를 먼저 설치한 뒤, 패치된 Nerd Font 버전을 직접 내려받습니다.
2. `ppa:rael-gc/ubuntu-fonts` 같은 서드파티 PPA(Personal Package Archive)를 추가합니다(보안성은 직접 확인해 주세요).
3. Nerd Fonts GitHub 저장소에서 직접 내려받아 수동으로 설치합니다(권장 방식이며 유연성이 가장 높습니다).

## apk -- Alpine Linux에 적용

`apk`는 Alpine Linux의 패키지 매니저로, 가볍고 안전하다는 점이 잘 알려져 있습니다.

**패키지 목록 갱신하기**

검색하고 설치하기 전에 로컬 패키지 목록을 갱신하는 것이 좋습니다:

```bash
sudo apk update
```

**폰트 검색하기**

폰트를 찾으려면 `apk search` 명령을 씁니다. 예를 들어:

```bash
apk search font-
```

`noto`처럼 특정 폰트를 찾으려면:

```bash
apk search font-noto
```

**폰트 설치하기**

Noto 폰트를 설치하려면:

```bash
sudo apk add font-noto
```

Fira Code 폰트를 설치하려면(제공되는 경우):

```bash
sudo apk add font-fira-code
```

**Nerd Fonts 관련 고려사항**

Alpine Linux의 공식 저장소는 Nerd Fonts를 직접 제공하는 항목이 많지 않습니다. 보통 다음과 같이 해야 합니다:
1. Nerd Fonts를 직접 내려받아 `/usr/share/fonts/TTF/`나 `/usr/local/share/fonts/` 같은 디렉터리에 넣습니다.
2. `fc-cache -fv`를 실행해 폰트 캐시를 갱신합니다.

## pacman -- Arch Linux, Manjaro, EndeavourOS 및 유사 배포판에 적용

`pacman`은 Arch Linux와 그 파생 배포판(Manjaro 등)의 패키지 매니저입니다.

**패키지 목록 갱신하기**

검색하고 설치하기 전에 로컬 패키지 DB를 동기화하는 것이 좋습니다:

```bash
sudo pacman -Sy
```

**폰트 검색하기**

폰트를 찾으려면 `pacman -Ss` 명령을 씁니다. 예를 들어:

```bash
pacman -Ss font
```

Nerd Fonts를 찾으려면:

```bash
pacman -Ss nerd-font
```

**폰트 설치하기**

Fira Code 폰트를 설치하려면:

```bash
sudo pacman -S ttf-fira-code
```

Noto CJK 폰트를 설치하려면:

```bash
sudo pacman -S noto-fonts-cjk
```

흔히 쓰는 Nerd Font(예: Hack Nerd Font)를 설치하려면:

```bash
sudo pacman -S ttf-hack-nerd
```

Nerd Fonts Symbols를 설치하려면(별도 심볼 폰트가 필요한 경우):

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**AUR(Arch User Repository) 관련 고려사항**

최신이거나 드문 Nerd Fonts는 공식 저장소에서 찾기 어려울 수 있지만 AUR(Arch User Repository)에서는 찾을 수 있습니다. AUR 패키지 설치에는 보통 AUR 헬퍼(`yay`나 `paru` 같은 것)가 필요합니다.

예를 들어 `yay`로 Fira Code Nerd Font를 설치하려면:

```bash
yay -S ttf-fira-code-nerd
```

## scoop -- Windows에 적용

`scoop`은 macOS의 Homebrew과 비슷한 Windows용 명령줄 설치기입니다. 소프트웨어 패키지를 "bucket"으로 정리해 관리합니다.

**Scoop 설치하기(아직 설치하지 않았다면)**

PowerShell에서 다음을 실행하세요:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # 한 번만 실행하면 됩니다
irm get.scoop.sh | iex
```

**폰트 bucket 추가하기**

Scoop의 폰트는 보통 `nerd-fonts`나 `extras` 같은 bucket에 있습니다. 먼저 이 bucket들을 추가해야 합니다:

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**폰트 검색하기**

폰트를 찾으려면 `scoop search` 명령을 씁니다. 예를 들어:

```powershell
scoop search font
```

Nerd Fonts를 찾으려면:

```powershell
scoop search nerd-font
```

**폰트 설치하기**

Fira Code Nerd Font를 설치하려면:

```powershell
scoop install fira-code-nerd-font
```

Hack Nerd Font를 설치하려면:

```powershell
scoop install hack-nerd-font
```

Noto Fonts를 설치하려면(`extras` bucket에 있을 수 있습니다):

```powershell
scoop install noto-fonts
```

**팁**

*   `scoop`으로 설치한 폰트는 보통 Windows 폰트 디렉터리에 자동으로 등록됩니다.
*   설치 후에는 새 폰트가 나타나도록 터미널이나 애플리케이션을 다시 시작해야 할 수 있습니다.
*   `scoop`은 Windows에서 폰트를 관리하는 매우 편리한 방법을 제공합니다. Nerd Fonts에 특히 그렇습니다.
