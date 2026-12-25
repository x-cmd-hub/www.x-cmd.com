---
url: /ko/start/get-started.md
---

# 시작하기 🚀

**X-CMD**에 오신 것을 환영합니다!
X-CMD는 작지만 강력한 **명령줄 도구 모음**입니다:

::::ul
:::li 🧩 내장 모듈
파일 관리, 네트워크 도구, 개발 지원 등을 다루는 **100개 이상의 x-cmd 기능 모듈**
:::
:::li 📦 패키지 관리자
**500개 이상의 도구**를 다루는 내장 패키지 관리자, root 권한 불필요
:::
:::li ☁️ AI 지원
대규모 언어 모델에 한 번의 클릭으로 접근할 수 있는 **클라우드 서비스와 AI 모듈** 통합
:::
::::

## 세 단계로 시작하기

:::::ol
::::li 1단계 · X-CMD 설치

터미널에서 다음 명령어를 실행하세요:

```sh
eval "$(curl https://get.x-cmd.com)"
```

설치가 자동으로 다음을 처리합니다:
- ✅ `~/.x-cmd.root`에 다운로드해 설치합니다
- ✅ 필요한 디렉터리를 만듭니다
- ✅ `x` 명령어를 불러오도록 `rc file`(예: `~/.bashrc`)을 갱신합니다

:::tip 설치 후
`x` 명령어를 바로 쓸 수 있습니다. 예를 들어:
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 다른 설치 방법은 [설치 가이드](/ko/start/.md), [x-install 시작하기](/ko/install/get-started.md)를 참고하세요
::::

::::li 2단계 · 자동 완성

X-CMD에는 기본으로 자동 완성이 들어 있습니다:
- <kbd>Tab</kbd>을 눌러 명령어와 옵션을 완성합니다
- 중국어/영어 프롬프트에 자동으로 맞춰집니다
- 완성 자료는 X-CMD와 함께 갱신됩니다

완성 자료를 직접 갱신하려면:

```sh
x advise man update
```
::::

::::li 3단계 · 명령줄 완전 정복

**🎨 터미널 꾸미기** 130개가 넘는 프롬프트 테마를 써 보세요:

```sh
x theme use dracula
```

**🌐 네트워크 확인** 더 직관적인 `ping` 출력:

```sh
x ping bing.com
```

**📦 도구 설치** root 권한 없이 Python 설치:

```sh
x env use python
```

**🤖 AI 사용** Gemini / OpenAI / DeepSeek / Grok / Ollama 같은 LLM 호출:

```sh
# 대화형 초기화
x chat --init

# LLM에 요청 보내기
@ "Docker에서 MySQL을 영구적으로 구성하려면?"
```
::::
:::::

## 업데이트와 제거

::::ul
:::li X-CMD 업데이트
```sh
x upgrade
```
:::
:::li X-CMD 제거
```sh
x uninstall self
```
:::
::::

## 다음 단계

💡 **더 둘러보기**:

::::ul
:::li [모듈 검색](/ko/mod/.md)
100개 이상의 기능 모듈을 둘러보고 블록 쌓기처럼 조합해 보세요
:::
:::li [x-cmd 패키지 검색](/ko/pkg/.md)
500개 이상의 보안 검증된 바이너리 도구를 만나보세요
:::
:::li [설치 명령어 검색](/ko/install/.md)
시스템 패키지 관리자와 서드파티 도구를 위한 설치 방법 모음
:::
::::

## FAQ

:::details Carapace와의 충돌 {open}

**충돌**: Carapace에 내장된 `x` 명령어 자동 완성이 x-cmd 자체의 자동 완성을 덮어씁니다.

**해결**: `~/.zshrc`, `~/.bashrc`, `elvish.rc`에서 x-cmd가 carapace보다 나중에 로드되도록 하세요.

자세한 정보: `x advise addon -h`와 `x advise autoload -h`
:::

:::details Zinit 플러그인과 충돌 {open}

**충돌**: Zinit에는 파일 추출용 `x`라는 플러그인이 있어 x-cmd와 충돌합니다.

**해결**:
1. Zinit의 `x` 플러그인을 끕니다
2. Zinit의 `x` 플러그인 이름을 바꿉니다
3. `~/.zshrc`에서 x-cmd가 `zinit`보다 나중에 로드되도록 합니다

**향후 계획**: 사용자가 x-cmd 별칭을 직접 정할 수 있게 하는 기능을 검토하고 있지만, 상당한 effort가 필요해 시간이 걸립니다.
:::

:::details X.org/Xquartz의 `X` 명령어와 충돌 {open}

**충돌**: macOS처럼 대소문자를 구분하지 않는 파일 시스템에서는 `X.org/Xquartz`의 `X` 명령어가 소문자 `x`로 호출되어 x-cmd와 충돌할 수 있습니다.

**영향 평가**: 보통 영향은 미미합니다. x-cmd의 실행 파일 이름은 `x-cmd`이므로 x-cmd 환경을 불러오지 않은 상태에서 `X`를 호출하면 `X.org`로 갑니다. 스크립트가 명시적으로 소문자 `x`를 쓰면서 x-cmd 환경이 로드된 경우에야 x-cmd가 의도치 않게 호출될 수 있습니다.

**해결**: 스크립트에서는 더 명시적인 `Xquartz` 명령어를 쓰세요. (`X`는 사실 `Xquartz`의 심볼릭 링크입니다.)
:::
