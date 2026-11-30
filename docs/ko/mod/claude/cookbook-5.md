---
url: /ko/mod/claude/cookbook-5.md
---

# DeepSeek-V4-Pro Max 모드와 1M 컨텍스트 활성화, 중국 플래그십 모델의 진력을 최대한

DeepSeek-V4-Pro 는 현재 중국의 가장 강력한 코딩 모델입니다:

- **최고 수준의 코드 성능**: Codeforces 3206(GPT-5.4 를 앞선다), LiveCodeBench 93.5, SWE Verified 80.6%
- **백만 토큰 컨텍스트**: 1M 컨텍스트 윈도우로 대규모 코드베이스도 여유롭게 다룰 수 있음
- **Max 추론 모드**: 켜면 추론이 훨씬 깊어져 복잡한 프로그래밍 작업에 최적화됨

`x claude ds` 는 Max 모드와 1M 컨텍스트가 미리 설정된 채로 제공됩니다. 별도의 수동 조정 없이 그대로 쓸 수 있습니다.

## 빠른 시작

### 1단계: DeepSeek API Key 설정하기

[DeepSeek 플랫폼](https://platform.deepseek.com/api_keys)에서 API Key 를 발급받은 뒤 명령 하나로 설정합니다:

```bash
x deepseek --cfg apikey=<DeepSeek API Key>
```

### 2단계: Claude Code 실행하기

```bash
x claude ds
```

이제 끝입니다.

## 자주 묻는 질문 (FAQ)

### Q: `x claude ds` 는 무엇을 자동으로 설정하나요?

`x claude ds` 는 세 가지를 뒤에서 처리합니다:

| 설정 항목 | 자동 설정 값 | 목적 |
|--------|-----------|------|
| 모델 | `deepseek-v4-pro[1m]` | 백만 토큰 컨텍스트 윈도우 활성화 |
| 추론 모드 | `max` | 가장 강력한 추론 능력 활성화 |
| 서브에이전트 모델 | `deepseek-v4-flash` | 단순한 작업에는 자동으로 가벼운 모델로 전환해 속도와 비용을 균형 있게 맞춤 |

`max` 모드는 추론 깊이를 크게 늘려 모델이 응답하기 전에 더 꼼꼼하게 생각할 수 있게 해 줍니다. 특히 복잡한 알고리즘, 여러 파일에 걸친 리팩터링, 까다로운 버그 수정에서 개선이 눈에 띕니다.

### Q: 왜 DeepSeek-V4-Pro + Max 모드가 코딩에 최고 선택인가요?

DeepSeek-V4-Pro의 API 가격은 주요 국제 모델의 1/5에서 1/10 수준에 불과합니다. AI 보조 프로그래밍을 자주 하는 개발자에게는 장기적으로 80% 이상 비용을 절약할 수 있습니다.

### Q: DeepSeek-V4-Pro 를 Claude Code 의 기본 모델로 어떻게 설정하나요?

다음 명령을 실행해 `x claude ds` 의 DeepSeek 설정을 `~/.claude/settings.json` 에 기록합니다. 그러면 이후 모든 `claude` 명령이 자동으로 DeepSeek 를 사용합니다:

```bash
x claude use ds
```

### Q: Max 모드나 1M 컨텍스트를 직접 켤 필요가 있나요?

아니요. `x claude ds` 는 기본적으로 `deepseek-v4-pro[1m]` 모델에 추론 강도를 `max` 로 설정해 둡니다. 별도 설정이 필요 없습니다.

### Q: V4-Flash 와 V4-Pro 의 차이는 무엇인가요?

| | V4-Pro | V4-Flash |
|---|---|---|
| 포지셔닝 | 플래그십, 가장 강력한 코드 능력 | 경량, 극단적인 비용 효율 |
| 총 파라미터 | 1.6T | 284B |
| 활성 파라미터 | 49B | 13B |
| 적합한 작업 | 복잡한 아키텍처, 대규모 리팩터링 | 일상적인 코드 완성, 단순한 질의응답 |

`x claude ds` 는 V4-Pro 를 메인 모델로, V4-Flash 를 서브에이전트 모델로 사용해 성능과 비용을 균형 있게 맞춥니다.
