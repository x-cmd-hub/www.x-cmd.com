---
url: /ko/mod/df.md
---
# x df

강화된 `df` 명령으로 `df`와 `mount` 출력을 결합합니다.

여러 출력 형식을 지원합니다: TUI 앱, CSV, TSV 및 원시 형식.



플랫폼별 열:
- Linux/Windows: 파일 시스템, 유형, 크기, 사용됨, 사용 가능, 사용률, Mounted_path, Mounted_attr
- macOS: 파일 시스템, 유형, 크기, 사용됨, 사용 가능, 용량, iused, ifree, %iused, Mounted_path, Mounted_attr


::: tip 기본 동작(--auto):
- TTY: 대화형 TUI
- 파이프 출력: TSV 형식
:::


## 예시

대화형 보기(TTY) 또는 TSV 출력(파이프)

```sh
x df
```

TUI 앱으로 디스크 사용량 보기

```sh
x df --app
```

디스크 정보를 CSV 형식으로 출력

```sh
x df --csv
```

디스크 정보를 TSV 형식으로 출력

```sh
x df --tsv
```

크기를 순수 숫자 형식으로 표시(단위 변환 없음)

```sh
x df --numeric
```

## 사용법

```sh
x df
```