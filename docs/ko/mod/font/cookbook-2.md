---
url: /ko/mod/font/cookbook-2.md
---

# 폰트 설치 후 꼭 해야 할 단계: 터미널 에뮬레이터와 편집기 설정하기

**중요 안내:** 시스템에 폰트를 설치하는 것만으로는(예: `x font install` 명령을 쓰는 것만으로는) 터미널 에뮬레이터나 코드 편집기가 그 폰트를 쓰지는 않습니다! 이 애플리케이션들을 직접 설정해서 새로 설치한 폰트를 쓰도록 알려 주어야 합니다. Nerd Font처럼 특별한 심볼을 포함한 폰트일수록 더 그렇습니다.

아래는 흔히 쓰는 터미널 에뮬레이터와 코드 편집기의 설정 방법 예시입니다:

## VS Code 내장 터미널

1. 왼쪽 아래 모서리의 Settings로 이동합니다.
2. 검색창에 `terminal.integrated.fontFamily`를 입력합니다.
3. 값을 설치한 Nerd Font의 이름으로 설정합니다. 예를 들어 `"FriaCode Nerd Font"`입니다.
4. 다음으로 `terminal.integrated.fontLigatures`를 검색하고, 이 옵션을 켜서 폰트 리규러를 활성화합니다(폰트가 지원하는 경우).

또는 JSON 설정 항목을 추가해도 됩니다

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1. 단축키 <kbd>Ctrl</kbd> + <kbd>,</kbd>로 Terminal 설정을 엽니다.
2. 'Defaults' 선택 --> 'Appearance'를 클릭해 수정 --> 'Font face' 항목에서 원하는 폰트를 고릅니다 --> 'Save'를 클릭합니다.
    ![terminal_font.win](/ko/image/start/terminal_font.win.1.webp)
2. 또는 왼쪽 탐색 바에서 설정하려는 `Profile`(예: `PowerShell`, `CMD`, `WSL`)을 선택합니다.
3. 또는 `Settings` 화면 왼쪽 아래의 "Open JSON File" 버튼으로 `settings.json` 파일을 열어 편집합니다:
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
              "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1. 단축키 <kbd>⌘</kbd> + <kbd>,</kbd>로 Terminal 설정을 엽니다.
2. `Profiles` -> `Text`로 이동합니다.
3. `Font` 항목에서 폰트를 검색해 선택합니다.
4. 목록에서 설치한 Nerd Font를 고릅니다. 예를 들어 `Fira Code Nerd Font`입니다.
5. 폰트가 리규러를 지원한다면(예: Fira Code) `Use ligatures`를 체크해 활성화합니다.

![iTerm2-SetupFont](/ko/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1. 단축키 <kbd>⌘</kbd> + <kbd>,</kbd>로 Terminal 설정을 엽니다.
2. 'Profiles' 선택 --> Font의 'Change...'를 클릭 --> 'Font face' 항목에서 원하는 폰트를 고릅니다.
    ![Terminal.app-SetupFont](/ko/image/start/terminal_font.darwin.1.webp)

## Warp (크로스 플랫폼)

1. 오른쪽 위 모서리의 아바타를 클릭 -> 'Settings'를 선택합니다.
2. 'font' 설정을 검색 -> 해당 폰트를 선택합니다.

![Warp-SetupFont](/ko/image/mod/font.2_2.webp)

## Alacritty (크로스 플랫폼)

1. `alacritty.yml` 설정 파일을 편집합니다(보통 `~/.config/alacritty/alacritty.yml`에 있습니다).
2. `font` 항목을 찾아 `normal`, `bold`, `italic`의 `family`를 설치한 Nerd Font의 이름으로 바꿉니다.
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # 설치한 폰트 이름으로 바꾸세요
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # 폰트 크기, 필요에 따라 조절하세요
    ```

## Kitty (크로스 플랫폼)

1. `kitty.conf` 설정 파일을 편집합니다(보통 `~/.config/kitty/kitty.conf`에 있습니다).
2. 다음 줄을 추가하거나 수정합니다:

    ```properties
    font_family         FriaCode Nerd Font # 설치한 폰트 이름으로 바꾸세요
    bold_font           auto
    italic_font         auto
    font_size           14.0 # 폰트 크기, 필요에 따라 조절하세요
    disable_ligatures   never # 리규러 활성화
    ```

## Ghostty (크로스 플랫폼)

`config` 설정 파일을 편집합니다(보통 `~/.config/ghostty/config`에 있습니다)

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1. `GNOME Terminal`을 엽니다 -> 오른쪽 클릭하거나 탐색에서 선택 -> `Preferences`.
2. 설정하려는 `Profile`을 선택합니다.
3. `Text` 탭에서 `Custom font`를 체크합니다.
4. 폰트 선택 버튼을 클릭한 다음, 설치한 Nerd Font를 고릅니다.

## Konsole (Linux)

1. 탐색 바에서 'Settings'를 선택해 설정을 엽니다.
2. `Profiles`에서 대상 `Profile`의 'New' 또는 'Edit'를 클릭합니다.
3. 설정을 입력한 뒤 'Appearance' -> Font 'Choose...'를 클릭하고, 설치한 Nerd Font를 고릅니다.

## Termux (Android)

1. 대상 폰트 파일의 이름을 바꾸고 `~/.termux/font.ttf`로 옮깁니다.
2. `termux-reload-settings` 명령을 실행해 변경 사항을 적용합니다.

:::tip
`font` 모듈로 폰트 리소스를 내려받은 뒤에는 Termux 환경인지 확인해 단일 폰트 인터랙티브 선택 모드로 진입합니다. 선택 후 <kbd>Enter</kbd> 키를 누르면 위 작업이 자동으로 수행되어 폰트가 활성화됩니다.

```sh
x font
```
:::

## 폰트 활성화 확인하기

설정을 마쳤다면 터미널 에뮬레이터나 코드 편집기를 꼭 **다시 시작**하세요. 그다음 아래 방법으로 폰트가 제대로 표시되는지 확인할 수 있습니다:

*   **Powerline/Oh My Posh/Starship 심볼 표시:** 이 도구들을 쓴다면 프롬프트에 화살표, 브랜치, 자물쇠 같은 특별한 심볼이 제대로 나타나는지 살펴보세요. Nerd Font 아이콘 문자 세트가 활성화됐는지 확인하는 가장 직접적인 방법입니다.
*   **파일 종류 아이콘 표시:** `x yazi` 또는 `x eza -l --icons` 명령을 사용합니다. 파일 관리자나 테마(Nerd Font를 적용한 `lsd`나 `eza` 등)가 지원한다면 파일과 폴더 아이콘이 표시됩니다.
*   **이모지 표시:** 터미널에서 이모지 문자 몇 개를 입력해(예: `😀🚀✨`) 제대로 색깔로 표시되는지 확인해 보세요.
*   **코드 리규러:** 리규러를 지원하는 폰트(Fira Code 등)를 설치했다면 터미널이나 VS Code에서 `->`, `=>`, `!=`, `===` 등을 입력해 더 보기 좋은 하나의 심볼로 합쳐지는지 확인해 보세요.

위 확인 과정이 모두 잘 되었다면 축하합니다! 새 폰트가 터미널과 편집기에서 성공적으로 활성화된 것입니다.
