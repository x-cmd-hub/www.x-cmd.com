---
url: /ko/mod/pixi/unuse.md
---
# x pixi unuse

사용자 환경에서 소프트웨어 패키지를 제거하는 것. `x pixi use rm` 또는 `pixi global uninstall`과 동일합니다.

## 예시

사용자 환경에서 jq를 제거하는 것은 `pixi global uninstall jq`를 실행하는 것과 같습니다

```sh
x pixi unuse jq
```

## 사용법

```sh
x pixi unuse <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |
