---
url: /ko/mod/seq/awk.md
---
# x seq awk

`x seq awk <range> '<awk-body>'`를 사용하면 전체 awk 프로그램을 실행할 수 있습니다. 반복은 awk 내부에서 제어됩니다. awk 본문은 `iter(e)` 함수 본문을 정의해야 합니다(기본값: `{ print e; }`). 초기화와 정리를 위해 BEGIN/END 블록을 포함할 수도 있습니다.

## 예시

전체 awk 모드로 2, 4, 6, 8, 10을 출력합니다.

```sh
x seq awk 1:5 '{ print e * 2; }'
```

1부터 5까지의 합을 계산하고 결과를 출력합니다.

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## 사용법

```sh
x seq awk
```