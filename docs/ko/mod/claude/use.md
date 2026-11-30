---
url: /ko/mod/claude/use.md
---
# x claude use

claude-code가 지정된 서드파티 모델 제공자를 사용하도록 설정


::: tip `use` 명령으로 claude-code를 서드파티 모델 제공자로 전환합니다(예: DeepSeek, Kimi 등).
이 명령은 ~/.claude/settings.json를 수정하여 적절한 환경 변수를 설정합니다.

지원되는 제공자: ds/deepseek, kimi, mm/minimax, mt/mthreads, glm/zhipu, sili, openrouter, doubao, ali, baidu, tencent, custom/other



올바른 방법 선택하기:
- 필요할 때마다 다른 모델을 사용하려면 `x claude mm`(MiniMax), `x claude glm`(Zhipu), `x claude or`(OpenRouter) 등의 명령을 사용하세요. 이 명령들은 해당 모듈에서 api key를 가져와 claude-code를 직접 실행합니다
- `claude` 명령이 항상 특정 제공자를 사용하게 하려면(예: `claude` 실행 시 항상 Zhipu glm) `x claude use glm`을 사용하세요. ~/.claude/settings.json에 설정을 기록합니다
- 현재 프로젝트에서만 특정 제공자를 사용하려면 `x claude use --project glm`을 사용하세요. 현재 프로젝트의 .claude/settings.local.json에 설정을 기록합니다
:::


## 예시

claude-code가 DeepSeek V4 모델을 사용하도록 설정 (전역)

```sh
x claude use ds
```

현재 프로젝트에 Zhipu glm 모델 사용 (프로젝트 수준 전용)

```sh
x claude use --project glm
```

현재 프로젝트에 MiniMax 모델 사용 (프로젝트 수준 전용)

```sh
x claude use --project mm
```

claude-code가 Xiaomi Token Plan을 사용하도록 설정

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

claude-code가 gpt-oss:20b 모델로 로컬 ollama 서비스를 사용하도록 설정

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## 사용법

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 모델 제공자 이름<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | 사용자 정의 API 엔드포인트 URL |
| `#3` | API 키 |
| `#4` | 모델 이름 |
| `#5` | 빠른 모델 이름 (선택 사항, 기본값은 모델 이름) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--project`, `-p` | 전역 설정 대신 프로젝트 수준 settings.local.json(.claude/settings.local.json)에 구성을 기록 |
