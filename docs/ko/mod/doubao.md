---
url: /ko/mod/doubao.md
---
# x doubao

Volcano Ark 플랫폼을 통해 Doubao 대형 모델에 접속


::: tip
- 공식 웹사이트: https://www.volcengine.com/product/doubao
- Doubao API 키 발급: https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- 대화형 환경에서 `x doubao init`을 사용하여 설정을 초기화합니다. 설정은 로컬에 저장됩니다.
- `x doubao --cfg apikey=<apikey>` 명령을 실행하여 액세스 키를 추가합니다.
:::


## 예시

Doubao 대형 언어 모델 테스트

```sh
@doubao "What is the history of the Great Wall?"
```

Doubao doubao-seed-1-8-251228 모델 테스트

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x doubao init](/ko/mod/doubao/init.md) | 대화형 모드로 설정 초기화 |
| [x doubao --cfg](/ko/mod/doubao/--cfg.md) | apikey, model 등 설정 항목 관리 |
| [x doubao --cur](/ko/mod/doubao/--cur.md) | 현재 세션 기본값 관리 |
