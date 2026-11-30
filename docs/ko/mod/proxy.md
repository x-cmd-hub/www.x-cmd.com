---
url: /ko/mod/proxy.md
---
# x proxy

프록시 설정 도구

## 예시

프록시 관련 환경 변수를 모두 127.0.0.1:7070 으로 설정

```sh
x proxy set 127.0.0.1:7070
```

셸 환경의 모든 프록시 설정을 해제

```sh
x proxy unset
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x proxy set](/ko/mod/proxy/set.md) | 셸 환경에 프록시를 설정합니다. 매개변수가 없으면 현재 설정(예: http_proxy, https_proxy)을 표시합니다 |
| [x proxy unset](/ko/mod/proxy/unset.md) | 셸 환경의 모든 프록시 설정을 해제 |
| [x proxy ls](/ko/mod/proxy/ls.md) | 프록시 관련 환경 변수 모두 표시 |
