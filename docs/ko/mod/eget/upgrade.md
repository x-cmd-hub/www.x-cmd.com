---
url: /ko/mod/eget/upgrade.md
---
# x eget upgrade

use 로 설치된 바이너리를 최신 릴리스로 갱신 (스냅 캐시가 있어 'use' 를 반복해도 자동 업그레이드되지 않음)


::: tip `x eget use <name>` 은(는) 업그레이드를 자동으로 확인하지 않습니다 — 첫 설치 이후 반복 호출은 항상 스냅 캐시에命中하며 네트워크 접근이 전혀 없습니다.
최신 릴즈를 얻으려면 명시적으로 `x eget upgrade` 를 실행해야 합니다.

인자도 `--all` 도 없는 맨 `x eget upgrade` 는 오용을 막기 위해 오류를 냅니다 — 이름 또는 `--all` 을(를) 전달하세요.

`update` 는 `upgrade` 의 별칭입니다 (eget에는 패키지 인덱스가 없으므로 둘은 동义词입니다).
:::


## 예시

업그레이드 가능한 모든 바이너리 미리 보기(파일 시스템 변경 없음)

```sh
x eget upgrade --dry-run --all
```

use 가 추적하는 모든 바이너리 업그레이드

```sh
x eget upgrade --all
```

binname 또는 owner/repo 로 일치하는 항목만 업그레이드

```sh
x eget upgrade fzf
```

## 사용법

```sh
x eget upgrade [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이름 또는 owner/repo (binname 은 정확히 일치, 그 외에는 owner/repo 에서 부분 문자열 일치) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--all` | use 가 추적하는 모든 바이너리 업그레이드 |
| `--dry-run` | 현재→최신 비교만 출력하며, 파일을 내려받거나 교체하지 않는다 |
