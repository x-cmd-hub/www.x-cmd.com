---
url: /ko/mod/gtb/cookbook-1.md
---

# x gtb - Project Gutenberg 전자책 검색 및 둘러보기

`x gtb` 모듈은 Project Gutenberg의 전자책을 검색하고 둘러보기 위한 편리한 명령줄 인터페이스를 제공합니다. Project Gutenberg은 퍼블릭 도메인 책으로 가득한 큰 디지털 도서관입니다.

## 책 검색하기

`search` 또는 `s` 명령으로 특정 조건에 맞는 책을 찾을 수 있습니다.

```bash
x gtb search [keyword]
```

예를 들어 "Dumas"가 포함된 책을 찾으려면:

```bash
x gtb search Dumas
```

`--csv` 파라미터로 결과를 CSV 형식으로 출력할 수도 있고, `--app` 파라미터로 인터랙티브 UI에서 볼 수도 있습니다:

```bash
x gtb search --csv Dumas  # CSV 형식 출력
x gtb search --app Dumas  # 인터랙티브 UI 보기
```

## 책 메타데이터 보기

`meta` 명령으로 책 데이터의 저장 위치를 확인하고 모든 책을 나열할 수 있습니다:

```bash
x gtb meta
```

`which` 하위 명령으로 책 데이터의 저장 위치를 확인할 수 있습니다:

```bash
x gtb meta which
```

마찬가지로 `ls` 하위 명령은 모든 책을 나열하며 `--csv`와 `--app` 파라미터를 지원합니다:

```bash
x gtb meta ls  # 모든 책 나열
x gtb meta ls --csv # CSV 형식 출력
x gtb meta ls --app # 인터랙티브 UI 보기
```

## DuckDuckGo로 검색하기

`x gtb : [keyword]` 명령은 DuckDuckGo를 사용해 Project Gutenberg 웹사이트에서 관련 정보를 검색합니다:

```bash
x gtb : dumas  # DuckDuckGo에서 "dumas" 검색
```

## 책 본문 내용 가져오기

`txt` 명령으로 지정한 책의 원문 텍스트 내용을 가져올 수 있습니다:

```bash
x gtb txt [book_id]
```

예를 들어 ID가 100인 책의 텍스트 내용을 가져오려면:

```bash
x gtb txt 100
```

## 책을 인터랙티브로 둘러보기

`show` 명령으로 책 내용을 인터랙티브하게 둘러볼 수 있습니다:

```bash
x gtb show [book_id]
```

예를 들어 ID가 100인 책을 인터랙티브로 둘러보려면:

```bash
x gtb show 100
```

## 브라우저에서 책 열기

`open` 명령은 기본 브라우저에서 책을 엽니다. EPUB, 텍스트, 메타데이터 세 가지 형식을 지원합니다:

```bash
x gtb open [book_id] [--pub|--txt|--meta]
```

예를 들어 ID가 100인 책의 EPUB 버전을 기본 브라우저에서 열려면:

```bash
x gtb open 100 --pub
```

## 빠른 시작

자주 쓰는 `x gtb` 명령 예시입니다:

::::ul
:::li `x gtb`
모든 책 나열
:::

:::li `x gtb search Dumas`
"Dumas"가 포함된 책 검색
:::

:::li `x gtb : dumas`
DuckDuckGo로 "dumas" 검색
:::

:::li `x gtb show 100`
ID가 100인 책의 상세 정보 확인
:::
::::

::: tip
더 많은 명령 사용법은 공식 문서를 참고하세요.
:::

자세한 내용은 [https://x-cmd.com](https://x-cmd.com)을 방문해 보세요
