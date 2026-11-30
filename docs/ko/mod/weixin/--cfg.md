---
url: /ko/mod/weixin/--cfg.md
---
# x weixin --cfg

WeChat 설정 관리


::: info
WeChat iLink 봇 설정. QR 코드로 로그인한 후 bot_token, bot_id, user_id가 필요합니다.
:::


## 예시

봇 설정 지정

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## 사용법

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | WeChat 설정 지정 |
| [x weixin --cfg get](#x-weixin-cfg-get) | WeChat 설정 출력 |


### x weixin --cfg set

WeChat 설정 지정


- **사용법**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | 봇 토큰(QR 로그인으로 획득) |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | 봇 ID(QR 로그인으로 획득) |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | 사용자 ID(QR 로그인으로 획득) |


### x weixin --cfg set bot_token=

봇 토큰(QR 로그인으로 획득)


- **사용법**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

봇 ID(QR 로그인으로 획득)


- **사용법**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

사용자 ID(QR 로그인으로 획득)


- **사용법**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

WeChat 설정 출력


- **사용법**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 설정 이름. 비어 있으면 모두 출력<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
