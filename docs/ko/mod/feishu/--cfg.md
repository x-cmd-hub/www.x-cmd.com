---
url: /ko/mod/feishu/--cfg.md
---
# x feishu --cfg

Feishu 설정 관리


::: info
Feishu 그룹 봇의 웹훅 URL을 얻는 방법: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## 예시

기본 초기화를 위한 webhook URL 설정하기

```sh
x feishu --cfg webhook=<webhook_url>
```

## 사용법

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | `webhook=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | Feishu 설정하기 |
| [x feishu --cfg get](#x-feishu-cfg-get) | Feishu 설정을 출력한다 |


### x feishu --cfg set

Feishu 설정하기


- **사용법**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | `webhook=` |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | 웹훅 URL |


### x feishu --cfg set webhook=

웹훅 URL


- **사용법**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

Feishu 설정을 출력한다


- **사용법**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 설정 키. 비어 있으면 모두 출력<br>`webhook` |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
