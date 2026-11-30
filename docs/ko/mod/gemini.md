---
url: /ko/mod/gemini.md
---
# x gemini

Gemini AI 모델 사용


::: tip
- Gemini API 키 가져오기: https://aistudio.google.com/app/api-keys
- 대화형 환경에서는 `x gemini init`으로 설정을 초기화합니다. 설정 정보는 로컬에 저장됩니다
- `x gemini --cfg apikey=<apikey>` 명령을 실행하여 액세스 키를 추가할 수 있습니다
- @gemini 명령으로 빠르게 사용할 수 있습니다
- 참고: x-cmd gemini 모듈(및 @gemini)은 Gemini API를 기반으로 하며 Google 공식 gemini-cli가 아닙니다. 공식 CLI를 사용하려면 `x env use gemini-cli`을 실행한 뒤 `gemini` 명령을 사용하세요
:::


## 예시

Git 커밋 메시지 생성

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

파일 내용을 중국어로 번역합니다(별칭 사용)

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

이미지를 AI에 업로드하고 내용을 생성합니다(별칭 사용)

```sh
@gemini --file pic.jpg  what is it
```

파일 내용을 중국어로 번역합니다

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

소비된 토큰 수 계산

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

모든 모델 나열

```sh
x gemini model ls
```

CentOS에 관한 위키피디아 내용을 바탕으로 대화

```sh
x wkp extract CentOS | @gemini
```
## 소개



Gemini 모듈은 x-cmd가 구동하는 Google의 대형 모델 Gemini용 명령줄 도구로, 주로 posix shell, awk, curl로 동작합니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gemini init](/ko/mod/gemini/init.md) | 대화형 모드에서 설정 초기화 |
| [x gemini --cfg](/ko/mod/gemini/--cfg.md) | apikey 등 설정 항목 관리 |
| [x gemini --cur](/ko/mod/gemini/--cur.md) | 현재 세션 기본값 관리 |
| [x gemini model](/ko/mod/gemini/model.md) | 모델 정보 가져오기 |
| [x gemini chat](/ko/mod/gemini/chat.md) | gemini와 대화 |
| [x gemini gg](/ko/mod/gemini/gg.md) | Gemini AI에서 Google 검색 도구를 호출하며, 기본적으로는 검색 결과 출처의 URL을 출력하지 않습니다 |
| [x gemini cli](/ko/mod/gemini/cli.md) | Google이 공식 출시한 Gemini CLI 사용 |
