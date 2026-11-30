---
url: /ko/mod/gg.md
---
# x gg

Google Gemini AI를 사용해 웹을 검색합니다. Google 검색과 AI 생성 답변을 결합합니다.

여러 출력 형식(markdown, 원본 텍스트), 출처 인용, 모델 선택을 지원합니다.

결과는 기본적으로 1시간 동안 캐시됩니다.


::: tip 출력 모드:
--md: Markdown 형식(TTY에서 기본값)

--raw: 서식 없는 일반 텍스트

--source: 출처 URL 포함(기본값: 동시 모드)

--source-detail: 출처와 내용 미리보기 포함

--source-raw: 출처 URL만 포함

--no-source: 출처 URL 없음



모델: gemini-2.5-pro, gemini-2.5-flash, gemini-2.0-flash

제공자: gemini(기본값), hub
:::


## 예시

예: x-cmd 소개 검색

```sh
x gg "What is x-cmd?"
```

예: 출처 URL 없이 검색

```sh
x gg --no-source "Who won the euro 2024?"
```

예: Markdown 형식의 답변 받기

```sh
x gg --md "Explain quantum computing"
```

예: 서식 없는 원본 텍스트 출력 받기

```sh
x gg --raw "Current bitcoin price"
```

예: 출처 URL과 함께 검색

```sh
x gg --source "Latest AI news"
```

예: 상세한 출처 콘텐츠와 함께 검색

```sh
x gg --source-detail "Python tutorial"
```

예: 복잡한 질문에 특정 모델 사용

```sh
x gg --model gemini-2.5-pro "Complex math problem"
```

예: 더 빠른 응답을 위해 flash 모델 사용

```sh
x gg --model gemini-2.5-flash "Quick answer"
```

예: 캐시 시간을 5분으로 설정

```sh
x gg --cache-time 5m "Weather today"
```

예: 안정적인 콘텐츠에는 캐시 시간을 1일로 설정

```sh
x gg --cache-time 1d "Historical facts"
```

예: 엔터프라이즈 검색에 hub 제공자 사용

```sh
x gg --provider hub "Enterprise search"
```

예: 텍스트를 gg로 파이프하여 설명 받기

```sh
echo "Explain this code" | x gg --md
```

## 사용법

```sh
x gg <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 검색 질문 또는 요청 내용 |
