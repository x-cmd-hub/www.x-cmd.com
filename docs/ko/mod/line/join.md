---
url: /ko/mod/line/join.md
---
# x line join

표준 입력의 모든 행을 지정된 구분자로 연결합니다. `--noblank`로 빈 줄을 건너뛸 수 있고, 선택적으로 `begin`/`end`를 지정해 각 요소를 감쌀 수 있습니다.


::: tip
스크립팅: `join_`
:::


## 예시

각 줄을 쉼표와 공백으로 연결한다.

```sh
echo -e "a\nb\nc" | x line join ", "
```

각 줄을 파이프 구분자로 연결한다.

```sh
seq 3 | x line join " | "
```

빈 줄을 건너뛰면서 각 줄을 연결한다.

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## 사용법

```sh
x line join
```