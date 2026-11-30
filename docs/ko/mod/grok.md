---
url: /ko/mod/grok.md
---
# x grok

xAI grok 모델 사용


::: tip
- xAI API 키 발급: https://console.x.ai/team/default/api-keys
- 대화형 환경에서는 `x grok init` 로 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다.
- `x grok --cfg apikey=<apikey>` 명령을 실행해 액세스 키를 추가할 수도 있습니다
- 이 모듈은 아직 공개 실험 단계입니다. 문제가 있으면 언제든 issue로 제보해 주세요.
:::


## 예시

xAI grok 모델 사용 테스트

```sh
@grok "What is the history of the Great Wall?"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x grok init](/ko/mod/grok/init.md) | 대화형 모드로 설정 초기화 |
| [x grok --cfg](/ko/mod/grok/--cfg.md) | apikey 및 모델 등 설정 항목 관리 |
| [x grok --cur](/ko/mod/grok/--cur.md) | 현재 세션 기본값 관리 |
| [x grok model](/ko/mod/grok/model.md) | 모델 보기 및 관리 |
