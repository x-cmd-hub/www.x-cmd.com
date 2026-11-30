---
url: /ko/mod/codex/cookbook-5.md
---

# `x codex doubao` - ChatGPT 계정 없이 Codex 를 Volcano Ark Coding Plan 에 연결하기

`x codex doubao` 는 Volcano Ark Coding Plan 으로 Codex 를 실행합니다. ChatGPT 계정은 필요 없고 `~/.codex/config.toml` 을 고치지도 않습니다.

## 빠른 시작

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
x codex doubao
```

아직 키가 없다면 [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) 에 가입한 뒤 [API 키 관리 페이지](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) 에서 키를 만드세요. 결제를 마치면 바로 쓸 수 있고, 모델이나 추론 엔드포인트를 따로 설정할 필요는 없습니다. Coding Plan 구독 키는 `apikey` 가 아니라 `codingapikey` 로 저장하세요.

처음 실행할 때 x-cmd 가 필요하면 Codex 를 자동으로 설치합니다. 대화, 명령 승인, 샌드박스 정책은 네이티브 Codex 와 똑같이 동작합니다.

키를 설정 파일에 남기고 싶지 않다면 환경 변수로 넘기면 됩니다:

```bash
export DOUBAO_API_KEY="<your Coding Plan API key>"
x codex doubao
```

인터랙티브 설정은 `x doubao init` 을 실행해 키, 모델, 프록시 설정을 채우면 됩니다.

기본 모델은 `doubao-seed-evolving` 이며, 요청은 전용 Coding Plan Responses API 엔드포인트를 사용합니다.

## 모델 바꾸기

이 플랜은 여러 주요 코딩 모델을 담고 있어서 언제든 전환할 수 있습니다:

| 모델 | 포지셔닝 |
|------|------|
| `doubao-seed-evolving` | 기본값. 작업별로 알맞은 모델을 고르는 Auto 라우팅 |
| `doubao-seed-2.1-pro` | Doubao 플래그십 코딩 모델 |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | 가볍고 빠른 일상 작업용 모델 |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | DeepSeek V4 시리즈 |
| `glm-5.3` / `glm-5.3-flash` | Zhipu GLM 시리즈 |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi 시리즈 |

doubao 모듈에서 `model` 설정을 바꾸면 전환됩니다:

```bash
x doubao --cfg model=deepseek-v4-pro
```

키를 다시 입력할 필요는 없고, 다음 `x codex doubao` 실행 시점에 반영됩니다. 현재 저장된 설정을 확인하려면:

```bash
x doubao --cfg cat
```

## Codex 에 추가 인자 전달하기

`x codex doubao` 뒤에 적은 인자는 그대로 `codex` 명령으로 전달되므로, 평소 쓰던 Codex 플래그가 그대로 동작합니다:

```bash
# 전체 자동 모드: 명령이 실패할 때만 승인 요청
x codex doubao --full-auto

# 단일 작업을 비대화형으로 실행
x codex doubao exec "이 저장소의 유틸리티 함수에 단위 테스트를 추가해줘"
```

## 자주 묻는 질문

:::details Volcano Ark Coding Plan 은 무엇인가요? {open}

Volcano Engine 이 제공하는 구독 서비스입니다. 토큰별 과금 대신 정해진 월 요금으로 넉넉한 사용 할당량을 얻습니다. 이 플랜은 여러 주요 코딩 모델(Doubao Seed, DeepSeek, GLM, Kimi)을 OpenAI Responses 프로토콜과 호환되는 전용 엔드포인트 뒤에 묶어 두기 때문에 Codex CLI 는 아무것도 바꾸지 않고 그대로 동작합니다.
:::

:::details 왜 `codingapikey` 이고 `apikey` 가 아닌가요? {open}

Volcano Ark 는 서로 독립적인 두 가지 자격 증명을 씁니다. `apikey` 는 사용량 과금 엔드포인트 `https://ark.cn-beijing.volces.com/api/v3` 용 일반 API 키이고, `codingapikey` 는 전용 엔드포인트 `https://ark.cn-beijing.volces.com/api/coding/v3` 용 Coding Plan 구독 키로, 플랜 할당량에서 차감됩니다. `x codex doubao` 는 `codingapikey` 를 읽습니다. 일반 키를 쓰면 인증에 실패합니다.
:::

:::details 기본 모델은 무엇이며 어떻게 바꾸나요? {open}

기본값은 `doubao-seed-evolving` 으로, Ark Auto 모델이 각 작업을 알맞은 내부 모델로 라우팅합니다. `x doubao --cfg model=<model>` 로 전환하면 됩니다. 예를 들어 `x doubao --cfg model=deepseek-v4-pro` 이고, 다음 `x codex doubao` 실행 시점에 반영됩니다.
:::

:::details ChatGPT 계정이 필요한가요? 중국 본토 네트워크에서 바로 동작하나요? {open}

ChatGPT 계정은 필요 없습니다. `x codex doubao` 는 실행할 때 API 키 인증을 강제하므로 Coding Plan 키만 있으면 됩니다. `ark.cn-beijing.volces.com` 엔드포인트는 Volcano Engine 의 베이징 리전에 호스팅되어 있어, 프록시 없이 중국 본토에서 바로 연결됩니다.
:::

:::details 인증 실패는 어떻게 진단하나요? {open}

먼저 `x doubao --cfg cat` 를 실행해 `codingapikey` 와 `model` 이 제대로 저장됐는지 확인하세요. 그다음 키가 유효한 Coding Plan 구독이 있는 계정에 속한 것인지 확인하세요. 일반 사용량 과금 키는 플랜 엔드포인트를 쓸 수 없습니다. 마지막으로 엔드포인트가 `https://ark.cn-beijing.volces.com/api/v3` 로 바뀌지 않았는지 확인하세요. 그 주소는 플랜 할당량을 쓰지 않습니다.
:::

:::details `x codex doubao` 와 `x codex ds` 는 어떻게 다른가요? {open}

`x codex ds` 는 공식 DeepSeek API(`api.deepseek.com`)에 연결되고 과금은 DeepSeek 계정을 통해 이뤄집니다. `x codex doubao` 는 Volcano Ark Coding Plan 에 연결돼 사용량이 구독 할당량에서 차감되며, 같은 플랜에서 GLM, Kimi 같은 모델도 쓸 수 있습니다. 둘 다 `--config` 덮어쓰기로 실행하고 서로 간섭하지 않습니다.
:::

:::details `config.toml` 을 직접 고치는 것과는 어떻게 다른가요? {open}

Volcano Engine 의 [공식 설정 가이드](https://www.volcengine.com/docs/82379/2556056) 에서는 `model_provider`, `base_url`, `wire_api` 같은 필드를 `~/.codex/config.toml` 에 직접 써서, ChatGPT 나 DeepSeek 로 돌아가려면 다시 고쳐야 합니다. `x codex doubao` 는 `--config` 로 Coding Plan 엔드포인트, 모델, `DOUBAO_API_KEY` 를 이번 실행에만 주입합니다. Codex 전역 설정은 건드리지 않으며 `x codex` 와 [`x codex ds`](/ko/mod/codex/cookbook-2.md) 와 함께 쓸 수 있습니다.
:::
