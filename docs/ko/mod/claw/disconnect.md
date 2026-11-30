---
url: /ko/mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

지정한 IM 플랫폼과의 연결을 끊고 메시지 수신을 중지합니다. 여러 플랫폼을 동시에 해제할 수 있습니다.

## 예시

시나리오: 서비스를 계속 실행한 채 WeChat, Telegram, Feishu 그룹을 일시적으로 연결 해제합니다

```sh
x claw disconnect weixin telegram feishu:groups
```

시나리오: 다른 그룹에 영향을 주지 않고 특정 Feishu 그룹만 연결 해제합니다

```sh
x claw disconnect feishu:oc_xxx
```

시나리오: WeChat의 모든 연결을 완전히 해제합니다

```sh
x claw disconnect weixin
```

## 사용법

```sh
x claw disconnect <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | IM 플랫폼 식별자. 여러 개 지정할 수 있으며 connect와 동일한 형식: `im` 또는 `im:chatid`.

    chatid 를 생략하면 해당 플랫폼의 모든 연결이 해제됩니다.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |
