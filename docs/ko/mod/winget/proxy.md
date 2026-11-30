---
url: /ko/mod/winget/proxy.md
---
# x winget proxy

winget이 사용하는 현재 프록시를 표시하거나 변경합니다

## 예시

winget이 사용하는 프록시를 설정합니다

```sh
x winget proxy use http://127.0.0.1:8234
```

현재 셸에서만 유효한 임시 프록시를 설정합니다(use보다 우선순위 높음)

```sh
x winget proxy try http://127.0.0.1:8234
```

## 사용법

```sh
x winget proxy
```