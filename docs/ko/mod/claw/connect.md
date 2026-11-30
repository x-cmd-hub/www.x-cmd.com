---
url: /ko/mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

지정한 IM 플랫폼에 연결하고 메시지 수신 채널을 활성화합니다. 여러 플랫폼을 동시에 연결할 수 있습니다.


::: tip
연결하기 전에 해당 IM 백그라운드 서비스가 시작되었는지 자동으로 확인합니다. 백그라운드 서비스는 연결할 때 자동으로 시작되고 연결을 끊으면 자동으로 중지됩니다.
:::

::: tip
Feishu 그룹에 연결할 때 chatid 는 oc_ 로 시작하는 그룹 ID 입니다. `x feishu group ls` 로 사용 가능한 그룹과 그 ID 를 나열할 수 있습니다. 먼저 Feishu 앱이 설정되어 있는지 확인하세요 (x feishu init).
:::

::: tip
`x claw connect --ls` 로 활성 연결을 확인한다
:::


## 예시

시나리오: 서비스가 올라온 후 WeChat, Telegram, 모든 Feishu 그룹을 한 번에 연결한다

```sh
x claw connect weixin telegram feishu:groups
```

시나리오: 필요할 때 특정 Feishu 그룹에 연결한다 (예: 특정 토론을 위한 경우)

```sh
x claw connect feishu:oc_xxx
```

시나리오: WeChat 만 연결한다. 단일 플랫폼만 사용하는 환경에 적합하다

```sh
x claw connect weixin
```

시나리오: 현재 활성화된 IM 연결이 무엇인지 확인한다

```sh
x claw connect --ls
```

## 사용법

```sh
x claw connect [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | IM 플랫폼 식별자이며 여러 개를 지정할 수 있습니다. 형식은 `im` 또는 `im:chatid` 입니다.
weixin, telegram, qywx 는 이름을 그대로 쓰면 되고, feishu 는 chatid 가 필요합니다. 예를 들어 `feishu:groups` 또는 `feishu:oc_xxx` 입니다.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--ls` | 현재 활성화된 연결을 나열한다 |
