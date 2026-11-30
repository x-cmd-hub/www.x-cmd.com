---
url: /ko/mod/epoch/river.md
---
# x epoch river

시간의 강 위의 몇 가지 좌표

## 예시

예제: 기준 연도와 해당 epoch 값을 출력 (파이프 시 TSV, tty에서는 자동 정렬)

```sh
x epoch river
```

예제: column로 파이프해 표 만들기 (--tsv 는 -s $'\t' 와 같음)

```sh
x epoch river | x column -t --tsv
```

## 사용법

```sh
x epoch river
```