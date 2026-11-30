---
url: /ko/mod/scorecard.md
---
# x scorecard

OpenSSF Scorecard는 오픈소스 프로젝트의 보안 및 베스트 프랙티스 준수 여부를 자동 평가하는, Open Source Security Foundation(OpenSSF)이 개발한 프로젝트입니다.

`x scorecard` 모듈은 scorecard.dev API 서비스를 더 간단한 명령으로 묶어 개발자와 사용자가 Scorecard를 활용하여 잠재적인 보안 위험을 식별할 수 있도록 돕습니다.


::: tip
`x scorecard help`를 실행하면 scorecard 명령의 도움말이 표시됩니다
:::


## 예시

github.com/ossf/scorecard 프로젝트의 OpenSSF Scorecard를 표시한다

```sh
x scorecard info github.com/ossf/scorecard
```

OpenSSF Scorecard가 지원하는 오픈소스 프로젝트를 찾는다

```sh
x scorecard search
```

github.com/ossf/scorecard 프로젝트의 OpenSSF Scorecard 보고서를 연다

```sh
x scorecard open github.com/ossf/scorecard
```

## 사용법

```sh
x scorecard [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `scorecard` 하위 명령이나 옵션을 확장한다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x scorecard info](/ko/mod/scorecard/info.md) | 오픈소스 소프트웨어의 OpenSSF Scorecard를 표시한다 |
| [x scorecard search](/ko/mod/scorecard/search.md) | OpenSSF Scorecard가 지원하는 오픈소스 프로젝트를 찾는다 |
| [x scorecard open](/ko/mod/scorecard/open.md) | 지정된 프로젝트의 OpenSSF Scorecard 보고서를 연다 |
| [x scorecard update](/ko/mod/scorecard/update.md) | 로컬 scorecard 인덱스 데이터를 갱신한다 |
