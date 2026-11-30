---
url: /ko/mod/codex/cookbook-2.md
---

# `x codex ds` - ChatGPT 계정이 필요 없습니다! Codex 를 DeepSeek AI 모델에 연결하는 문턱은 제로입니다

DeepSeek V4 시리즈가 이제 OpenAI Responses API 를 지원하기 때문에, Codex 가 DeepSeek 를 백엔드 모델로 직접 쓸 수 있습니다. OpenAI 모델에서 접근성이나 지연 시간, 비용 문제가 생긴다면 DeepSeek 로 바꾸는 편이 더 안정적이고 저렴한 선택입니다.

## DeepSeek API Key 받기

::::ol
:::li DeepSeek 플랫폼에 가입하고 로그인하기
[DeepSeek 플랫폼](https://platform.deepseek.com/api_keys) 에 접속해 계정을 만듭니다.
:::

:::li API 키 만들기
"API Keys" 페이지에서 새 키를 생성합니다. 관리와 사용량 확인이 편하도록 프로젝트별로 따로 키를 만드는 것을 권합니다.
:::
::::

## DeepSeek 으로 Codex 실행하기

키를 설정한 뒤 x-cmd 단축 명령으로 Codex 를 시작합니다.

::::ol
:::li x-cmd 에서 DeepSeek 설정하기
```bash
x deepseek init
# 또는 직접 설정: x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li Codex 실행하기
```bash
x codex ds
```
:::
::::

환경 변수로 바로 시작할 수도 있습니다:

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

`x codex ds` 는 기본적으로 `deepseek-v4-flash` 모델을 쓰고 `https://api.deepseek.com` 의 DeepSeek Responses API 엔드포인트에 연결합니다. 에이전트 워크플로와 CLI 조작은 네이티브 ChatGPT 모델과 거의 같습니다.

## 공식 DeepSeek 설정 스크립트와 무엇이 다른가요?

공식 DeepSeek 설정 가이드는 보통 `~/.codex/config.toml` 과 `models.json` 을 직접 편집해서 DeepSeek 모델과 provider 항목을 전역 설정에 쓰라고 안내합니다. 동작은 하지만 몇 가지 단점이 있습니다:

- **기존 설정을 건드립니다**: `~/.codex/config.toml` 에 이미 `model`, `provider`, 승인 정책, MCP, hooks 같은 설정이 들어 있다면 직접 편집하다가 그 설정들이 깨질 수 있습니다.
- **모델 전환이 번거롭습니다**: OpenAI 로 돌아가려면 설정을 다시 편집해야 합니다.

`x codex ds` 는 다른 접근을 취합니다. Codex 의 `--config` 인자로 DeepSeek 설정을 **이번 실행에만 적용되는 덮어쓰기**로 전달합니다:

- **전역 설정은 그대로**: 지금 실행 중인 Codex 프로세스에만 영향을 주고, 원래의 `config.toml` 과 `models.json` 은 손대지 않습니다.
- **OpenAI 와 DeepSeek 를 함께 쓸 수 있음**: 평소대로 `x codex` 를 실행하면 OpenAI 설정을 그대로 쓰고, `x codex ds` 를 실행하면 임시로 DeepSeek 로 바꿉니다.
