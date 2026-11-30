---
url: /ko/mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

BISCORING(양방향 교차 플랫폼 점수 매기기) 실행 — 대상 플랫폼용으로 설계된 에셋만 세고, 하드 충돌 폴백은 거부합니다


::: tip `detect-test` 와 같은 형태지만 BISCORING 을 사용합니다. 각 에셋은 6개 플랫폼 전체에 대해 점수가 매겨지며, 대상 플랫폼 후보는 그 플랫폼에서의 점수가 플랫폼 간 최댓값과 같을 때만 집계됩니다(해당 플랫폼용으로 설계된 에셋).
업스트림이 바이너리를 제공하지 않은 경우(예: darwin/amd64 의 h5i), 단일 플랫폼 점수 매기기는 점수 5 의 하드 충돌 폴백을 내놓습니다. scoring2 는 올바르게 실패하여 업스트림의 빈틈을 드러냅니다.

`x eget download` / `resolve` 의 기본 알고리즘은 여전히 scoring 입니다. 전환하려면 `___X_CMD_EGET_DETECT_MODE=scoring2` 를 설정하세요.
:::


## 예시

h5i 의 BISCORING 결과 보기 (Intel Mac 에서는 실패해야 함)

```sh
x eget detect-scoring2 h5i-dev/h5i
```

darwin/arm64 에서의 BISCORING (aarch64-apple-darwin 을 선택해야 함)

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## 사용법

```sh
x eget detect-scoring2 [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-s`, `--system` |  | 대상 플랫폼 (기본값은 현재 시스템) |
| `-t`, `--tag` |  | 릴리스 버전 태그 지정 |
