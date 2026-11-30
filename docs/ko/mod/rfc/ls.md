---
url: /ko/mod/rfc/ls.md
---
# x rfc ls

모든 RFC 문서 나열하기


::: tip
grep/awk/jq로 넘기나요? 기본 출력은 TSV입니다
:::

::: tip
분석을 위해 Excel/pandas로 가져오려면 --csv 로 CSV를 받으세요
:::

::: tip
tty에서 대화식으로 탐색하시나요? 플래그를 생략하면 TUI가 tty 기본값으로 동작합니다
:::


## 예시

Excel/pandas 가져오기용 CSV 출력

```sh
x rfc ls --csv
```

tty에서 탐색하기 위한 대화형 TUI 열기

```sh
x rfc ls --app
```

## 사용법

```sh
x rfc ls [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--csv` | CSV로 출력(스프레드시트 또는 pandas 가져오기용) |
| `--tsv` | TSV로 출력 — 파이프 사용 시 기본 형식이며, 명확성을 위해 명시적으로 유지됩니다 |
| `--app` | 대화형 TUI 열기(tty 기본값이기도 함) |
