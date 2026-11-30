---
url: /ko/mod/termux/prepare.md
---
# x termux prepare

Termux에서 x-cmd가 더 잘 동작하도록 필요한 패키지를 설치합니다

## 예시

Termux에서 x-cmd가 더 잘 동작하도록 권장 패키지를 모두 설치합니다. x termux prep all과 같습니다

```sh
x termux prep
```

Termux에서 x-cmd가 더 잘 동작하도록 최소 권장 패키지를 설치합니다

```sh
x termux prep min
```

## 사용법

```sh
x termux prepare|prep <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 설치할 패키지 집합 (기본값은 all, 후보: min, all) |
