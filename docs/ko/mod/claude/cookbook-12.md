---
url: /ko/mod/claude/cookbook-12.md
---

# Claude Code 를 Volcano Ark Coding Plan 에 연결하기

[Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) 은 바이트댄스의 클라우드 사업부인 Volcano Engine 에서 제공하는 구독형 AI 코딩 패키지입니다. 정해진 월 요금으로 많은 요청 할당량을 사게 됩니다(공식적으로 Claude Pro 에 포함된 할당량의 몇 배). Claude Code, Cursor, Cline 같은 주요 코딩 도구와 함께 쓸 수 있습니다.

`x claude doubao` 는 엔드포인트, 키, 모델 설정을 이미 한 묶음으로 담고 있습니다. Anthropic 계정이 필요 없고 `~/.claude/settings.json` 을 손으로 고칠 필요도 없습니다. 명령 하나로 해당 플랜을 향해 Claude Code 가 실행됩니다.

## 빠른 시작

### 1단계: Coding Plan 가입하고 API 키 받기

::::ol
:::li Coding Plan 가입하기
[Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) 페이지를 열고 가입하세요(Lite 플랜은 한정 기간 CN¥9.9 가격으로 시작합니다).
:::

:::li API 키 만들기
[Volcano Ark API 키 관리 페이지](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) 에서 키를 만드세요. 키가 **Coding Plan** 이 활성화된 계정에 속한 것인지 확인하세요.
:::
::::

### 2단계: API 키 설정하기

Coding Plan 은 자체 설정 키인 `codingapikey` 를 씁니다(사용량 과금 방식의 `apikey` 와 별개입니다):

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
```

인터랙티브 마법사가 한 번에 모든 것을 설정해 줄 수도 있습니다:

```bash
x doubao init
```

### 3단계: Claude Code 실행하기

```bash
x claude doubao
```

이것으로 끝입니다. 이제 모든 대화, 도구 호출, 서브에이전트 작업이 Volcano Ark Coding Plan 에서 돌아가고, 인터페이스는 늘 쓰던 Claude Code 그대로입니다.

## 모델 바꾸기

이 플랜은 Doubao 모델로만 제한되지 않습니다. 하나의 구독으로 여러 주요 코딩 모델을 이용할 수 있습니다:

| 모델 | 포지셔닝 |
|------|------|
| `doubao-seed-evolving` | 기본값. 작업별로 알맞은 모델을 고르는 Auto 라우팅 |
| `doubao-seed-2.1-pro` | Doubao 플래그십 코딩 모델 |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | 가볍고 빠른 일상 작업용 모델 |
| `deepseek-v4-pro` / `deepseek-v4-flash` | DeepSeek V4 시리즈 |
| `glm-5.3` / `glm-5.3-flash` | Zhipu GLM 시리즈 |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi 시리즈 |

doubao 모듈에서 모델 설정을 바꾸세요:

```bash
x doubao --cfg model=deepseek-v4-pro
```

다음 `x claude doubao` 실행 시점에 반영됩니다. 키를 다시 입력할 필요는 없습니다.

## 기본값으로 설정하기

평범한 `claude` 명령도 Volcano Ark 로 넘기려면 다음을 실행하세요:

```bash
x claude use doubao
```

이 설정은 `~/.claude/settings.json` 에 기록되고, 이후 Claude Code 를 실행할 때마다 Coding Plan 을 자동으로 사용합니다. 공식 Anthropic API 로 돌아가려면 `x claude unuse` 를 실행하세요.

## 자주 묻는 질문

### Q: Volcano Ark Coding Plan 은 무엇인가요?

Volcano Engine 이 제공하는 구독 서비스입니다. 토큰별 과금 대신 정해진 월 요금으로 넉넉한 사용 할당량을 얻습니다. 이 플랜은 여러 주요 모델(Doubao Seed, DeepSeek, GLM, Kimi)을 Anthropic 호환 엔드포인트 뒤에 묶어 두기 때문에 Claude Code 는 아무것도 바꾸지 않고 그대로 동작합니다.

### Q: 왜 `apikey` 가 아니라 `codingapikey` 인가요?

Volcano Ark 는 서로 독립적인 두 가지 자격 증명을 씁니다:

- `apikey`: 사용량 과금 엔드포인트용 일반 API 키입니다.
- `codingapikey`: 전용 엔드포인트 `https://ark.cn-beijing.volces.com/api/coding` 에 쓰는 Coding Plan 구독 키로, 플랜 할당량에서 차감됩니다.

`x claude doubao` 는 `codingapikey` 를 읽습니다. 일반 키를 쓰면 인증에 실패합니다.

### Q: `x claude doubao` 는 뒤에서 무엇을 설정하나요?

실행 그 한 번에 한해서만 아래 환경을 주입하며, 전역 설정은 건드리지 않습니다:

| 설정 항목 | 값 |
|---------|-------|
| API 엔드포인트 | `https://ark.cn-beijing.volces.com/api/coding` |
| 메인 모델 | `doubao-seed-evolving` (`x doubao --cfg model=` 로 덮어쓰기 가능) |
| 서브에이전트 모델 | 메인 모델과 동일 |
| 추론 강도 | `auto` (Auto 라우팅이 결정) |

### Q: 중국 본토에서 바로 동작하나요?

네. 엔드포인트가 Volcano Engine 의 베이징 리전에 호스팅되어(`ark.cn-beijing.volces.com`) 프록시 없이 직접 연결되고 지연 시간도 안정적입니다.

### Q: 사용량 확인이나 인증 문제 진단은 어떻게 하나요?

먼저 키가 제대로 저장됐는지 확인하세요:

```bash
x doubao --cur codingapikey model
```

키가 없다고 보고되면 `x doubao --cfg codingapikey=<key>` 를 다시 실행하세요. 인증이 실패한다면 키가 속한 계정에 사용량 과금 크레딧만 있는 게 아니라 유효한 Coding Plan 구독이 있는지 확인하세요.
