---
url: /ko/mod/line/count.md
---
# x line count

표준 입력이나 파일의 줄 수를 센다. `wc -l`과 같지만 숫자만 출력한다.


::: tip
스크립팅: `count_`
:::


## 예시

여러 파일의 줄 수를 센다(합계를 출력한다).

```sh
x line count LICENSE .gitignore
```

표준 입력의 줄 수를 센다.

```sh
x line count <LICENSE
```

## 사용법

```sh
x line count
```