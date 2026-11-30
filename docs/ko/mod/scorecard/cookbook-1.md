---
url: /ko/mod/scorecard/cookbook-1.md
---

# x scorecard - OpenSSF Scorecard 보안 평가

OpenSSF Scorecard 는 오픈소스 보안 재단(Open Source Security Foundation, OpenSSF)이 만든 프로젝트로, 오픈소스 프로젝트의 보안 상태와 모범 사례 준수 여부를 자동으로 평가합니다. `x scorecard` 모듈은 scorecard.dev API 서비스를 더 단순한 명령어로 감싸, 개발자와 사용자가 Scorecard 로 잠재적인 보안 위험을 파악하기 쉽게 만듭니다.

## 도움말 보기

`x scorecard help` 명령어를 실행하면 사용할 수 있는 모든 하위 명령어와 옵션에 대한 도움말을 볼 수 있습니다.

## 프로젝트 보안 점수 보기 (info/i)

`info` 또는 `i` 하위 명령어로 지정한 오픈소스 프로젝트의 OpenSSF Scorecard 점수를 확인할 수 있습니다. GitHub 저장소 주소처럼 프로젝트 주소를 넘겨주면 됩니다.

```bash
x scorecard info github.com/ossf/scorecard
```

이 명령어는 프로젝트의 점수 결과를 보여줍니다. `--json`, `--yaml`, `--csv` 파라미터로 출력 형식을 지정할 수도 있습니다:

```bash
x scorecard info --json github.com/ossf/scorecard  # JSON 형식 출력
x scorecard info --yaml github.com/ossf/scorecard  # YAML 형식 출력
x scorecard info --csv github.com/ossf/scorecard   # CSV 형식 출력
```

## 지원되는 프로젝트 검색 (search/s)

`search` 또는 `s` 하위 명령어로 OpenSSF Scorecard 가 지원하는 오픈소스 프로젝트를 검색할 수 있습니다. 검색어를 넘겨주세요:

```bash
x scorecard search kubernetes
```

## 프로젝트 리포트 열기 (open)

`open` 하위 명령어로 지정한 프로젝트의 OpenSSF Scorecard 리포트를 엽니다:

```bash
x scorecard open github.com/ossf/scorecard
```

기본 브라우저가 설정되어 있다면 해당 프로젝트의 Scorecard 리포트 페이지가 열립니다.

## 로컬 인덱스 업데이트 (update)

`update` 하위 명령어는 로컬 Scorecard 인덱스 데이터를 갱신해, 최신 프로젝트 정보를 확보하게 해 줍니다:

```bash
x scorecard update
```

## 사용 예시

::::ul
:::li 프로젝트의 OpenSSF Scorecard 보기
`x scorecard info github.com/ossf/scorecard`
:::

:::li "kubernetes" 키워드가 포함된 프로젝트 검색
`x scorecard search kubernetes`
:::

:::li 프로젝트의 OpenSSF Scorecard 리포트 열기
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
OpenSSF Scorecard 로 오픈소스 프로젝트의 보안 상태를 평가할 수 있습니다
:::

## 더 알아보기

자세한 내용은 [https://x-cmd.com](https://x-cmd.com) 에서 확인하세요.
