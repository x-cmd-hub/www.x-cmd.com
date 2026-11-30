---
url: /ko/start/alacritty.md
---

# Alacritty - 빠르고 크로스 플랫폼인 OpenGL 터미널 에뮬레이터

**Alacritty**는 성능을 앞세워 만들어진 터미널 에뮬레이터로, **미니멀한 디자인, 압도적인 속도**, **크로스 플랫폼 호환성** 덕분에 개발자 사이에서 널리 쓰입니다. Rust로 개발했고 OpenGL로 GPU 가속 렌더링을 해, 텍스트가 많은 상황에서도 스크롤과 반응성을 부드럽게 유지합니다.

탭, 원격 연결, 멀티 페인 배치 같은 복잡한 기능을 넣어 만든 많은 터미널과 달리, Alacritty는 **한 가지 일을 잘하는 데** 집중합니다: **빠르고, 안정적이고, 보기 좋은 터미널 경험**을 제공하는 것입니다. 명령줄 매니아든, 시스템 관리자든, 깔끔하고 효율적인 터미널 도구를 찾는 개발자든 Alacritty는 이상적인 선택입니다.

![alacritty.bat](/ko/image/start/alacritty.bat.webp)

## 설치

Alacritty는 주류 플랫폼을 지원합니다. 공식 사전 빌드 패키지를 쓰거나, 필요에 따라 소스에서 빌릴 수 있습니다.

::::ul
:::li Windows
설치 방법은 두 가지입니다:

- **[설치 프로그램(.msi)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — 클릭만 하면 자동으로 설치되고 시작 메뉴 바로가기도 생깁니다
- **[포터블(.exe)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — USB 드라이브에서 직접 실행하거나 설치 없이 쓸 수 있는 환경에 적합합니다
:::

:::li Linux
Alacritty는 모든 배포판에 대해 사전 빌드 패키지를 제공하지 않지만, 소스에서 쉽게 빌릴 수 있습니다:

1. 의존성 설치 (Ubuntu 기준):
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. Rust 툴체인 설치:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. 소스 복제 후 컴파일:
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

컴파일된 바이너리는 `target/release/alacritty`에 있습니다.

👉 설치 안내 전문 보기: [Linux 설치 가이드](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
공식 `.dmg` 패키지를 제공합니다: [Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

다운로드한 뒤 더블클릭으로 열고 **Alacritty**를 Applications 폴더로 끌어다 놓으면 설치가 끝납니다.

또는 Homebrew로 설치할 수도 있습니다:
```bash
brew install --cask alacritty
```
:::
::::

## 설정

Alacritty는 설정 파일에 TOML 형식을 씁니다. 이해하기 쉽고, 읽기 편하고, 고치기도 간단합니다. 설정 파일을 통해 폰트 스타일, 색상 테마, 키 바인딩, 커서 스타일, 창 동작 등 세부를 자유롭게 조정할 수 있습니다.

::::ul
:::li 설정 파일 위치
- Linux/macOS: `~/.config/alacritty/alacritty.toml`
- Windows: `%APPDATA%\alacritty\alacritty.toml`

처음 실행할 때 설정 파일이 없으면 Alacritty는 내장 기본값을 사용합니다.
:::

:::li 폰트 설정 예시
Alacritty가 크기 14의 `FiraCode Nerd Font`를 쓰도록 설정하는 예:

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

더 자세한 설정 문서는 [공식 설정 매뉴얼](https://alacritty.org/config-alacritty.html)을 참고하세요.
:::

:::li X-CMD와 함께 쓰기
폰트를 설정한 뒤 `x-cmd`의 `theme` 모듈로 명령어 하나만 실행하면 테마 스타일을 전환할 수 있습니다:

```bash
x theme --app
```

![alacritty.theme.1](/ko/image/start/alacritty.theme.1.webp)

`x-cmd`에 통합된 서드파티 꾸미기 도구, 예를 들어 [Oh My Posh](/ko/mod/ohmyposh.md)와 [Starship](/ko/mod/starship.md)도 쓸 수 있습니다:

![alacritty.theme.2](/ko/image/start/alacritty.theme.2.webp)
:::
::::

## 프로젝트 자료

- GitHub 저장소: [github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- 색상 테마 저장소: [alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
