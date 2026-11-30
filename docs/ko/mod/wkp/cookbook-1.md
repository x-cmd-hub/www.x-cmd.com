---
url: /ko/mod/wkp/cookbook-1.md
---

# x wkp - 위키백과 검색과 정보 추출

`x wkp` 모듈은 위키백과를 검색하고 정보를 추출하는 편리한 명령어 세트를 제공합니다. 여러 검색 방식과 출력 형식을 지원하고, 사용자 정의 프록시와 API 엔드포인트도 지정할 수 있습니다.

## 초기 설정

처음 쓰기 전에 `init` 명령어로 인터랙티브 초기 설정을 하는 것을 권합니다:

```bash
x wkp init
```

이 명령어는 네트워크 프록시(선택)와 API 엔드포인트(선택) 설정을 한 단계씩 안내합니다. `--cfg` 명령어로 직접 설정할 수도 있습니다:

```bash
# 프록시 설정
x wkp --cfg proxy=http://your_proxy:port

# API 엔드포인트 설정 (선택)
x wkp --cfg endpoint=https://your_api_endpoint
```

현재 세션 설정 확인하기:

```bash
x wkp --cfg cat
```

현재 세션 설정을 지우고 기본값으로 되돌리기:

```bash
x wkp --cfg clear
```

## 위키백과 페이지 검색하기

`search` 명령어로 제목으로 위키백과 페이지를 검색합니다:

```bash
x wkp search OpenAI
```

이 명령어는 기본적으로 텍스트 형식으로 검색 결과를 출력합니다. `-j` 또는 `-y` 파라미터를 쓰면 JSON 이나 YAML 형식으로 출력할 수 있습니다:

```bash
# JSON 형식 출력
x wkp search -j OpenAI

# YAML 형식 출력
x wkp search -y OpenAI

# CSV 형식 출력
x wkp search --csv OpenAI

# 인터랙티브 UI 로 보기
x wkp search --app OpenAI
```

## 페이지 발췌 내용 가져오기

`extract` 명령어로 지정한 위키백과 페이지의 발췌 내용을 가져옵니다:

```bash
x wkp extract OpenAI
```

`-j` 또는 `-y` 파라미터로 출력 형식을 바꿀 수도 있습니다:

```bash
# JSON 형식 출력
x wkp extract -j OpenAI

# YAML 형식 출력
x wkp extract -y OpenAI
```

## 검색 추천 받기

`suggest` 명령어로 위키백과 검색 추천을 받아옵니다:

```bash
x wkp suggest OpenAI
```

## DuckDuckGo 검색 사용하기

`ddgo` 명령어로 DuckDuckGo 와 위키백과 검색을 결합합니다:

```bash
x wkp ddgo: OpenAI
```

DuckDuckGo 로 "OpenAI" 관련 위키백과 정보를 검색합니다.

## 위키백과 페이지 열기

`open` 명령어로 검색한 위키백과 페이지를 기본 브라우저에서 엽니다:

```bash
x wkp open OpenAI
```

## 빠른 검색과 발췌

`hop` 명령어로 페이지 제목을 빠르게 검색하고 첫 번째 결과의 발췌 내용을 출력합니다:

```bash
x wkp hop OpenAI
```

## 세션 기본값 관리

`--cur` 명령어로 현재 세션의 기본값을 관리합니다:

```bash
# 프록시 설정
x wkp --cur set proxy=http://your_proxy:port

# API 엔드포인트 설정 (선택)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
x wkp 은 text, JSON, YAML, CSV, 인터랙티브 UI 등 여러 출력 형식을 지원합니다
:::

## 요약

`x wkp` 모듈은 위키백과와 상호작용하기 위한 강력한 도구 모음을 제공합니다. 유연한 명령어와 설정 옵션 덕분에 위키백과 정보를 쉽게 검색하고 추출하고 둘러볼 수 있습니다. 자세한 내용은 홈페이지를 방문해 보세요: [https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
