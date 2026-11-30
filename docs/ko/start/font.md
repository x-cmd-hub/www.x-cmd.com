---
url: /ko/start/font.md
---

# 플랫폼별 폰트 설치 방법

요즘 많은 터미널 도구와 UI 꾸미기 솔루션은 아이콘, 심볼, 장식 문자를 제대로 표시하기 위해 추가 폰트 패키지를 씁니다. 흔한 활용 사례는 이렇습니다:

- **파일 목록 표시 개선**: `lsd` 같은 도구가 파일 타입 아이콘으로 가독성을 높여 줍니다
- **터미널 프롬프트 꾸미기**: [starship](/ko/mod/starship.md), [ohmyposh](/ko/mod/ohmyposh.md), [x theme](/ko/mod/theme.md) 같은 도구가 Git 상태, 작은 아이콘, 그 밖의 장식 정보를 표시하기 위해 폰트에 의존합니다

이 도구들은 보통 [Nerd Fonts](https://www.nerdfonts.com/) 프로젝트의 패치된 폰트를 씁니다. Nerd Fonts에는 인기 폰트(FiraCode, Hack, JetBrains Mono 등)의 패치 버전이 들어 있으며 Powerline 심볼과 수천 개의 아이콘이 포함됩니다.

::::ol
:::li 폰트 다운로드 및 설치
`x font` 모듈로 폰트를 찾아 다운로드합니다:

```bash
# fzf 대화형 TUI를 켜서 폰트를 고르고 다운로드
x font i

# 특정 폰트를 직접 다운로드
x font install nerd/FiraCode
```

> `x font` 모듈에 대한 자세한 내용은 [전용 문서](/ko/mod/font/cookbook-1.md)를 참고하세요.
:::

:::li 터미널 폰트 설정
시스템에 폰트를 설치한 뒤에는 터미널 에뮬레이터에서 그 폰트를 쓰도록 직접 설정해야 합니다.

**Windows Terminal**
1. 터미널 설정 열기 --> "Defaults" 선택 --> "Appearance" 클릭 --> Font face 필드에서 원하는 폰트 선택 --> "Save" 클릭
   ![terminal_font.win](/ko/image/start/terminal_font.win.1.webp)
2. 또는 터미널의 `settings.json`을 열어 `font.face`를 원하는 폰트 이름으로 설정합니다:
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

설정을 마친 뒤 터미널을 다시 시작해 폰트가 적용되도록 하세요.

**macOS Terminal**
1. 터미널 설정 열기 --> "Profile" 선택 --> "Change" 폰트 클릭 --> Font 필드에서 원하는 폰트 선택
   ![terminal_font.darwin](/ko/image/start/terminal_font.darwin.1.webp)

설정을 마친 뒤 터미널을 다시 시작해 폰트가 적용되도록 하세요.

아이콘이 여전히 제대로 표시되지 않으면 터미널에 폰트 이름이 올바르게 설정됐는지 확인하거나, 다른 Nerd Font 변종으로 바꿔 보세요.
:::
::::

## 자주 묻는 질문

:::details 다른 터미널 에뮬레이터와 코드 편집기의 폰트는 어떻게 설정하나요? {open}

더 많은 터미널 에뮬레이터와 코드 편집기의 설정 방법은 [전용 문서](/ko/mod/font/cookbook-2.md)를 참고하세요.
:::
