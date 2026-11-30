---
url: /ko/mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

x claw 백그라운드 서비스 시작


::: tip x-claw-service 데몬만 시작하며 IM 플랫폼은 자동으로 연결되지 않습니다.
시작 후 `x claw connect <im>` 로 플랫폼을 연결할 수 있습니다. 예:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    활성 IM 채팅이 있으면 서비스 하트비트가 연결을 유지합니다.



    없으면 연결 가능한 추천 플랫폼이 로그에 남습니다.
:::


## 예시

시나리오: claw 백그라운드 서비스 시작

```sh
x claw start
```

시나리오: 서비스 시작 후 WeChat을 수동으로 연결합니다

```sh
x claw connect weixin
```

시나리오: 서비스 시작 후 모든 Feishu 그룹을 수동으로 연결합니다

```sh
x claw connect feishu:groups
```

## 사용법

```sh
x claw start
```