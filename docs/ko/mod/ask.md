---
url: /ko/mod/ask.md
---
# x ask

AI에 요청을 보내고 답변을 받습니다.



특징:
- 불필요한 설명과 사고 과정을 걸러내고 깨끗한 결과만 출력
- 코드 생성, 텍스트 처리, 질의응답 등 다양한 상황 지원


::: tip 모범 사례:
1. 직접적인 결과를 얻으려면 요청을 구체적으로 서술하세요
2. 코드를 요청할 때 프로그래밍 언어를 명시하세요
3. 실패 시 0이 아닌 종료 코드를 반환하므로 스크립트와 함께 사용 가능
:::


## 예시

예시: AI에게 설명 요청

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

예시: Python 코드 생성

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

예시: Conventional Commits 형식의 커밋 메시지 생성

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

예시: 텍스트 번역 후 번역문만 출력

```sh
x ask "Translate 'hello world' into French, output translation only"
```

예시: 긴 텍스트를 글머리 기호로 요약

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## 사용법

```sh
x ask
```