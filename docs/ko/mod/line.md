---
url: /ko/mod/line.md
---
# x line

행 단위 처리를 위한 함수


::: tip
대부분의 하위 명령에는 스크립팅용으로 결과를 `x_` 변수에 저장하는 `_` 접미사 변형이 있습니다 (예: `join_`, `count_`, `indexof_`).
:::

::: tip
`x uni`, `x uno`, `x duo`는 `x line uni`, `x line uno`, `x line duo`의 단축형입니다. 행에 대한 집합 연산입니다.
:::

::: tip
`from`과 `split` 계열은 외부 명령을 피하기 위해 순수 셸을 사용합니다. 큰 문자열에는 `tr`을 사용하는 편이 좋습니다.
:::


## 예시

중복된 행 제거 (`sort | uniq`보다 빠름).

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

구분자로 행을 연결합니다.

```sh
seq 5 | x line join ", "
```

각 행을 접두사와 접미사로 감쌉니다.

```sh
seq 3 | x line wrap "[" "]"
```

각 행을 printf 스타일 패턴으로 서식 지정합니다.

```sh
seq 3 | x line prf "item_%s\n"
```

각 인수를 새 줄에 출력합니다.

```sh
x line prln a b c
```

행을 두 개씩 묶습니다 (출력: pair 1 2, pair 3 4, pair 5 6).

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

패턴과 일치하는 행을 필터링합니다.

```sh
seq 10 | x line minus 3 5 7
```

콜론으로 구분된 문자열을 행으로 나눕니다.

```sh
x line from "$PATH"
```

사용자 지정 구분자로 문자열을 나눕니다.

```sh
x line split ";" "a;b;c"
```

첫 번째 일치 항목의 행 번호를 찾습니다.

```sh
x line indexof pattern file.txt
```

파일의 행 수를 셉니다.

```sh
x line count LICENSE .gitignore
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x line uni](/ko/mod/line/uni.md) | 표준 입력의 행을 중복 제거하고 각 행의 첫 번째 등장만 출력합니다. O(1) 조회를 위해 집합을 사용하므로 `sort | uniq`보다 빠릅니다. |
| [x line duo](/ko/mod/line/duo.md) | 표준 입력에서 중복된 행을 찾아 출력하되 두 번째 등장 순서를 유지합니다. 특정 필드를 검사하는 `-f field`와 사용자 지정 필드 구분자인 `-s separator`를 지원합니다. |
| [x line uno](/ko/mod/line/uno.md) | 표준 입력에서 유일한 행을 찾아 출력하되 첫 번째 등장 순서를 유지합니다. |
| [x line join](/ko/mod/line/join.md) | 표준 입력의 모든 행을 지정된 구분자로 연결합니다. `--noblank`로 빈 줄을 건너뛸 수 있고, 선택적으로 `begin`/`end`를 지정해 각 요소를 감쌀 수 있습니다. |
| [x line wrap](/ko/mod/line/wrap.md) | 표준 입력의 각 줄에 접두사와 접미사를 붙인다. |
| [x line count](/ko/mod/line/count.md) | 표준 입력이나 파일의 줄 수를 센다. `wc -l`과 같지만 숫자만 출력한다. |
| [x line prf](/ko/mod/line/prf.md) | printf 스타일의 형식 문자열로 표준 입력의 각 줄을 서식화하여 출력한다. |
| [x line prln](/ko/mod/line/prln.md) | 인수를 각각 별도의 줄로 출력한다. |
| [x line minus](/ko/mod/line/minus.md) | 표준 입력의 줄을 필터링하여 지정한 패턴과 일치하는 줄을 제거한다. |
| [x line args](/ko/mod/line/args.md) | 표준 입력의 줄을 n개씩 묶고 각 묶음을 셸 함수로 처리한다. |
| [x line arg1](/ko/mod/line/arg1.md) | 표준 입력의 각 줄을 한 줄씩 $1로 셸 함수에 전달한다. |
| [x line from](/ko/mod/line/from.md) | 구분자로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다. 콜론, 쉼표, 공백을 구분자로 자동 감지한다. |
| [x line fromcomma](/ko/mod/line/fromcomma.md) | 쉼표로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다. |
| [x line fromcolon](/ko/mod/line/fromcolon.md) | 콜론으로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다. |
| [x line fromeq](/ko/mod/line/fromeq.md) | 등호로 구분된 문자열을 파싱하고 각 요소를 새 줄에 출력한다. 환경 변수 같은 `key=value` 쌍을 파싱하는 데 유용하다. |
| [x line split](/ko/mod/line/split.md) | 지정된 구분자로 문자열을 나누고 각 요소를 새 줄에 출력한다. |
| [x line indexof](/ko/mod/line/indexof.md) | 파일 또는 표준 입력에서 대상 문자열이 포함된 첫 줄의 줄 번호를 찾는다. |
| [x line contain](/ko/mod/line/contain.md) | 파일 또는 표준 입력에 대상 문자열이 있는지 확인하고, 발견되면 0을 반환한다. |
