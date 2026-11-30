---
url: /ko/mod/column.md
---
# x column

GNU `column`의 awk 재구현으로 100% 호환됩니다. 구분자 텍스트를 표로 정렬하거나 여러 줄을 나란히 배치합니다. TTY에서는 제목 행을 자동으로 반전 표시하며, 테이블 모드는 열별 색상과 N행마다 밑줄을 지원합니다


::: tip
`column` 처럼 그대로 사용하면 됩니다. `x column -t -s : file` 은 GNU `column -t -s : file` 과 같고 옵션을 먼저 씁니다
:::

::: tip
`--tsv` 는 `-t -s $'\t'` 의 축약형입니다. `--csv` 는 먼저 `x tsv fromcsv` 로 입력을 TSV 로 바꾼 뒤 `-t -s $'\t'` 로 표를 만드며, 따옴표로 감싼 필드도 올바르게 처리합니다
:::

::: tip
기본 구분자는 공백이며, 연속된 공백은 자동 병합됩니다(GNU column 과 동일). 빈 셀을 유지하려면 -n 을 추가하세요
:::

::: tip
-t 를 쓰지 않으면 채우기 모드가 됩니다. 각 줄이 하나의 항목으로 `-c <width>` (기본값은 터미널 너비, 없으면 80) 안에서 나란히 배치되므로 `ls | x column` 에 알맞습니다
:::

::: tip
색상 지정은 tty를 인식합니다. stdout 가 단말이면 제목 행(1행)을 `\033[7m...\033[0m` 로 반전 표시하고, 그 외에는 그대로 둡니다. 파이프이면 원시 바이트가 나와 `... | grep` 결과가 깨끗합니다
:::

::: tip
NO_COLOR=1 로 끄고, --color 로 강제로 켜고, --no-color 로 강제로 끕니다
:::

::: tip
내부는 순수 shell + awk 입니다. 파싱은 lib/main 에서 하고, 정렬과 색상은 lib/awk/table.awk 와 lib/awk/fill.awk 에서 처리합니다
:::

::: tip
`column` 이 없는 환경(busybox 컨테이너, Alpine 이미지, 최소 rootfs)에 바로 대체로 쓸 수 있습니다. dash + awk 만 있으면 동작하며 추가 의존성이 없습니다
:::


## 예시

예시: /etc/passwd 의 TSV 출력을 표로 정렬

```sh
x passwd --tsv | x column --tsv
```

예시: epoch river 출력을 표로 정렬 (파이프하면 자동 TSV)

```sh
x epoch river | x column --tsv
```

예시: CSV 출력을 표로 정렬 (--csv 가 따옴표로 감싼 필드를 내부에서 처리)

```sh
x csv file.csv | x column --csv
```

예시: `ps` 출력을 표로 정렬 (기본값은 공백 구분, 연속 공백은 자동 병합)

```sh
ps -eo pid,user,comm | x column -t
```

시나리오: -t 없이: `ls` 출력을 나란한 열로 배치 (터미널 너비에 맞춤)

```sh
ls | x column
```

시나리오: 색상을 강제로 끄기 (NO_COLOR 규칙 준수)

```sh
NO_COLOR=1 x column -t -s : file
```

시나리오: 색상을 강제로 켜고 페이징을 위해 `less -R`로 파이프

```sh
x column -t -s : --color file | less -R
```

## 사용법

```sh
x column
```