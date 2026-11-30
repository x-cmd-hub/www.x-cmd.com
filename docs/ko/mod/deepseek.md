---
url: /ko/mod/deepseek.md
---
# x deepseek

DeepSeek AI 모델 사용


::: tip
- DeepSeek API 키 발급: https://platform.deepseek.com/api-keys
- 대화형 환경에서는 `x deepseek init` 로 설정을 초기화합니다. 설정은 로컬에 저장됩니다.
- `x deepseek --cfg apikey=<apikey>` 명령을 실행하여 액세스 키를 추가합니다.
:::


## 예시

DeepSeek V3 모델 사용 테스트

```sh
@ds "What is the history of the Great Wall?"
```

DeepSeek 추론 모델 사용 테스트

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x deepseek init](/ko/mod/deepseek/init.md) | 대화형 모드로 설정 초기화 |
| [x deepseek --cfg](/ko/mod/deepseek/--cfg.md) | apikey, model 등 설정 항목 관리 |
| [x deepseek --cur](/ko/mod/deepseek/--cur.md) | 현재 세션 기본값 관리 |
| [x deepseek b](/ko/mod/deepseek/b.md) | 사용자의 현재 잔액 조회 |
