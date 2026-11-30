---
url: /ko/mod/se/cookbook-1.md
---

# x se - Stack Exchange 검색 도구

`x se` 모듈은 Stack Exchange 네트워크의 질문과 답변을 효율적으로 검색하고 탐색하기 위한 강력한 명령줄 도구입니다. 여러 가지 검색 방식을 지원하고 다양한 출력 형식을 제공해, 사용자가 필요한 정보를 빠르게 찾기 쉽게 합니다.

## 초기 설정 (설정 불필요)

`x se` 모듈은 초기 설정 없이 바로 사용할 수 있습니다.

## 질문 검색

`search` 또는 `s` 명령어로 특정 조건에 맞는 질문을 검색합니다.

```bash
x se search "how to use jq"
```

이 명령어는 Stack Exchange 네트워크에서 "how to use jq" 를 포함하는 질문을 검색합니다.

`-j` 또는 `--json` 파라미터로 JSON 형식 출력을, `-c` 또는 `--csv` 파라미터로 CSV 형식 출력을 할 수 있고, `--app` 파라미터를 쓰면 인터랙티브 UI 로 결과를 볼 수 있습니다.

```bash
x se search -j "how to use jq"  # JSON 출력
x se search -c "how to use jq"  # CSV 출력
x se search --app "how to use jq" # 인터랙티브 UI
```

## 사이트별 검색

검색 명령어 뒤에 사이트 약어를 붙이면 어느 Stack Exchange 사이트를 검색할지 지정할 수 있습니다. 예를 들어 Ask Ubuntu 에서 "how to use jq" 를 검색하려면:

```bash
x se :au search "how to use jq"
```

지원되는 사이트 약어 목록은 `x se site ls` 명령어로 볼 수 있습니다. `x se site domain <abbreviation>` 를 쓰면 약어에 대응하는 전체 도메인 이름을 확인할 수 있습니다.

## 질문의 답변 가져오기

`question` 또는 `q` 명령어로 지정한 질문의 답변을 가져옵니다. 질문 ID 를 넘겨야 합니다.

```bash
x se question 75261408
```

이 명령어는 ID 가 75261408 인 질문의 답변을 가져옵니다. 마찬가지로 `-j`, `-c`, `--app` 파라미터로 출력 형식과 열람 방식을 조절할 수 있습니다. `--showall` 파라미터를 쓰면 정답 하나만이 아니라 질문의 모든 답변을 보여줍니다.

```bash
x se question --app 75261408 # 인터랙티브 답변 열람
x se question --showall 75261408 # 모든 답변 보기
```

## 특정 답변 가져오기

`answer` 또는 `a` 명령어로 지정한 답변의 상세 정보를 가져옵니다. 답변 ID 를 넘겨야 합니다.

```bash
x se answer <answer_id>
```

## DuckDuckGo 검색 사용

`x se ddgo` 명령어로 DuckDuckGo를 사용해 Stack Exchange 사이트의 정보를 검색할 수 있습니다. 사이트 약어와 검색어를 넘겨야 합니다.

```bash
x se ddgo :stackoverflow "how to use python"
```

이 명령어는 Stack Overflow 에서 "how to use python" 을 DuckDuckGo로 검색합니다.

::: tip
x se 는 JSON, CSV, 인터랙티브 UI 등 여러 출력 형식을 지원합니다
:::

## 요약

`x se` 모듈은 Stack Exchange 네트워크를 효율적으로 검색하고 탐색하기 위한 단순하고 쓰기 쉬운 명령줄 인터페이스를 제공합니다. 유연한 검색 옵션과 다양한 출력 형식 덕분에 서로 다른 사용자의 요구를 충족할 수 있습니다. 자세한 내용은 [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se) 에서 확인하세요.
