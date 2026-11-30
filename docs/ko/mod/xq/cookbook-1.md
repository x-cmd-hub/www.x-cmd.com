---
url: /ko/mod/xq/cookbook-1.md
---

# xq - XML 과 HTML 을 위한 스위스 아rmy 나이트

XML 과 HTML 데이터를 다룰 때면 서식이 엉망이거나 특정 정보를 뽑아내기 어려울 때가 많습니다. xq 라는 이 강력한 명령줄 도구는 스위스 아rmy 나이트처럼 다양한 과제를 쉽게 해결해 줍니다! 엉망인 코드를 정돈하고, 필요한 데이터를 정확히 뽑아내고, 심지어 데이터를 바로 쓸 수 있는 JSON 형식으로 바꿔 줄 수 있습니다.

`x xq` 모듈은 xq 도구를 자동으로 준비해 주고, 인터랙티브 repl 같은 편리한 기능도 제공합니다.

## XML 과 HTML 포맷 맞추기: 코드를 읽기 좋게 만들기

xq 의 가장 칭찬받는 기능 중 하나가 강력한 포맷팅 능력입니다. 엉망인 XML 과 HTML 코드를 잘 정돈된 구조로 바꿔 가독성과 유지보수성을 높여 줍니다.

**XML 파일 포맷 맞추기:**

명령어 하나면 됩니다:

```bash
x xq <your-xml-file-path>
```

`<your-xml-file-path>` 를 실제 XML 파일 경로로 바꾸면 됩니다. xq 가 XML 코드를 자동으로 예쁘게 정리해 명확한 형식으로 보여 줍니다.

**HTML 파일 포맷 맞추기:**

HTML 파일은 `-m` 파라미터만 더 붙이면 됩니다:

```bash
x xq -m <your-html-file-path>
```

마찬가지로 `<your-html-file-path>` 를 실제 HTML 파일 경로로 바꾸면 됩니다.

**파이프로 들어오는 XML 데이터 처리하기:**

XML 데이터가 파이프로 들어온다면, 예를 들어:

```bash
x html testdata 301 | x xq
```

xq 는 이를 완벽히 처리해, 파이프에서 나온 XML 데이터를 바로 포맷해 줍니다.

## XPath 와 CSS 선택자: 정확한 데이터 추출

xq 의 진짜 힘은 강력한 데이터 추출 능력에 있습니다. XPath 와 CSS 선택자로 목표 데이터를 수술적으로 정확하게 뽑아낼 수 있습니다.

**XPath 선택자:**

- 이름이 "body" 인 모든 노드의 텍스트 내용 추출:

```bash
x html testdata 301 | x xq -x "//body"
```

- 모든 "h1" 노드의 "code" 속성 값 추출:

```bash
x html testdata 301 | x xq -x "//h1/@code"
```

**CSS 선택자:**

- CSS 선택자 "body > center" 로 내용 추출:

```bash
x html testdata 301 | x xq -q "body > center"
```

- CSS 선택자 "head > center" 에 맞는 노드의 "attr" 속성 값 추출:

```bash
x html testdata 301 | x xq -q "head > center" -a attr
```

- 태그를 포함한 "head" 노드 내용 추출:

```bash
x html testdata 301 | x xq -n -q "head"
```

## JSON 출력: 다른 도구와의 매끄러운 연동

xq 는 데이터를 추출하는 것에 그치지 않고, 추출한 데이터를 JSON 형식으로 바꿔서 다른 도구와 워크플로에 매끄럽게 연동할 수 있게 해 줍니다.

```bash
x html testdata 301 | x xq -j
```

이 명령어는 처리한 XML/HTML 데이터를 JSON 구조로 바꿉니다. `--compact` 와 `-d`(최대 깊이 지정) 같은 옵션으로 JSON 출력 형식을 조절할 수 있습니다.

## 고급 옵션: 세밀한 제어

xq 는 동작을 더 정밀하게 제어할 수 있는 고급 옵션도 제공합니다:

- `-c|--color`: 색상 출력을 켜서 결과를 더 눈에 띄게 합니다.
- `--no-color`: 색상 출력을 끕니다.
- `--indent <number>`: 들여쓰기 공백 수를 지정해 코드 배치를 제어합니다.
- `--tab`: 들여쓰기에 탭을 씁니다.
- `-e|--extract <selector>`: 단일 노드만 추출해 데이터를 더 정밀하게 지정합니다.

::: tip
xq 는 XML/HTML 에서 데이터를 정확히 추출할 수 있도록 XPath 와 CSS 선택자를 지원합니다
:::

## 요약: XML/HTML 처리 고민과 작별하세요

xq 는 강력하고 유연하며 쓰기 쉬운 XML 과 HTML 처리 도구입니다. 포맷 맞추기, 데이터 추출, JSON 변환을 하나로 합쳐, 모든 개발자와 데이터 사이언티스트에게 없어서는 안 될 조수가 됩니다. 지금 바로 이 예제들을 실행해 보고, xq 의 더 많은 기능을 살펴보며, XML/HTML 처리 고민에서 벗어나세요!
