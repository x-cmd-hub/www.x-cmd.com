---
url: /ko/mod/install/--report.md
---
# x install --report

소프트웨어의 최신 프로젝트 카드(인기도, 최근 활동, scorecard) 표시


::: tip x-cmd-install-stat에서 latest.card.yml을 가져오고 1일 동안 캐시하므로 fzf 미리보기가 매번 다시 가져오지 않습니다.
fzf 선택 패널 오른쪽에 표시되는 내용이기도 합니다.
:::


## 예시

jq의 최신 프로젝트 카드 표시

```sh
x install --report jq
```

jq의 원본 카드 YAML 출력

```sh
x install --report --yml jq
```

## 사용법

```sh
x install --report [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조회할 소프트웨어 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yml` | 렌더링된 카드 대신 원본 카드 YAML 출력 |
