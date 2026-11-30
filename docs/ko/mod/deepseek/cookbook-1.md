---
url: /ko/mod/deepseek/cookbook-1.md
---

# x deepseek - 명령줄에 DeepSeek AI 서비스 통합하기

## DeepSeek API KEY 받기

새 사용자에게 `DeepSeek` 는 `10` 위안에 해당하는 무료 API 할당량을 제공해 AI 서비스를 경험해 볼 수 있게 합니다.

::: tip
DeepSeek 계정에 가입하고 로그인한 뒤 https://platform.deepseek.com/api_keys 에서 API Key 를 받을 수 있습니다
:::

`DeepSeek` 계정에 가입하고 로그인한 뒤 [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) 에서 `DeepSeek API Key` 를 받을 수 있습니다.

받는 순서는 다음과 같습니다:

::::ol
:::li API Keys 페이지 방문하기
[https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) 웹페이지를 엽니다
:::

:::li 새 API Key 만들기
왼쪽 메뉴의 `API keys` 옵션을 클릭 -> `Create new API key` 버튼을 클릭합니다
![deepseek.api_key_1.webp](/ko/image/mod/deepseek.api_key_1.webp)
:::

:::li 이름을 입력하고 생성하기
팝업 폼의 `Name` 을 입력 -> `Create API key` 버튼을 클릭합니다
![deepseek.api_key_2.webp](/ko/image/mod/deepseek.api_key_2.webp)
:::

:::li API Key 복사하기
생성이 완료되면 `Copy` 버튼을 클릭해 `API keys` 를 클립보드로 복사합니다
![deepseek.api_key_3.webp](/ko/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
API Key 는 안전하게 보관하고 유출되지 않도록 주의하세요.
:::

## x-cmd deepseek 설정 초기화하기

`x-cmd` 는 `DeepSeek` 서비스를 설정하고 `DeepSeek` 의 `AI` 기능을 명령줄에서 바로 쓸 수 있도록 편리한 명령을 제공합니다.

다음 명령을 실행하면 빠르게 설정을 마칠 수 있습니다:

```sh
x deepseek init
```

![init.webp](/ko/image/mod/deepseek.init.webp)

이 명령을 실행하면 TUI 설정 화면이 나타납니다. 이 화면에서 얻은 `DeepSeek API Key` 를 지정된 위치에 붙여넣고, `execute` 로 이동한 뒤 Enter 를 누르면 초기화 설정이 끝납니다.

## DeepSeek AI 서비스 사용하기

`x-cmd` 는 명령줄에서 `DeepSeek` 의 `AI` 서비스를 쓰기 위한 `@ds` 명령을 제공합니다.

::::ul
:::li 즉각적인 도움말과 답변 받기
```sh
@ds "명령 하나로: 파일 소유자 변경하기"
```
![deepseek.chat_1](/ko/image/mod/deepseek.chat_1.en.webp)
:::

:::li 코드 파일 해석하기
```sh
@ds -f ./code.py "이 코드에 잠재적인 문제가 있는지 확인해줘"
```
![deepseek.chat_2](/ko/image/mod/deepseek.chat_2.en.webp)
:::

:::li 명령 실행 결과 분석하기
```sh
jq --help | @ds
jq --help | @ds "JSON 파일에서 특정 필드의 값을 추출하는 방법"
```
![deepseek.chat_3](/ko/image/mod/deepseek.chat_3.en.webp)
:::
::::

위 방법으로 `DeepSeek AI` 를 작업 흐름에 통합할 수 있어, 개발 작업 중 언제 어디서든 `DeepSeek AI` 를 쓸 수 있습니다.

---

[더 보기] deepseek 모듈에 대해 더 알고 싶다면 x-cmd 공식 웹사이트 - x-cmd.com/mod/deepseek 를 방문해 보세요
