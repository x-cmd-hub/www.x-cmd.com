---
url: /ko/mod/yq.md
---
# x yq

yq (YAML Query)는 YAML, JSON, XML을 처리하는 경량 프로세서로, 주로 YAML 데이터를 질의하고 추출하는 데 사용됩니다.

`x yq`는 yq 명령을 기반으로 하며 yq 사용 경험을 개선하기 위해 설계된 확장 모듈입니다. 구체적인 개선 사항은 다음과 같습니다:
1. yq 명령 설치 단순화: 현재 환경에 yq 명령이 없는 경우 `x yq`는 x-cmd pkg 시스템을 통해 사용자의 환경에 영향을 주지 않는 방식으로 yq를 다운로드하고 설치합니다.
2. `repl` 명령 제공: fzf를 사용하여 YAML 데이터를 대화형으로 읽고 탐색할 수 있는 방법을 제공합니다.

## 예시

`x ascii --yml` 명령의 결과를 처리하도록 대화형 모드 활성화

```sh
x ascii --yml | x yq r
```

test.yml을 처리하도록 대화형 모드 활성화

```sh
x yq r test.yml
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x yq repl](/ko/mod/yq/repl.md) | 대화형 YAML 뷰어를 사용하여 YAML 데이터 읽기 및 탐색 |
| [x yq --cmd](/ko/mod/yq/--cmd.md) | yq 명령을 직접 실행 |
