---
url: /ko/mod/zhipu.md
---
# x zhipu

Zhipu AI 모델 사용


::: tip
- Zhipu 공식 웹사이트: https://bigmodel.cn
- Zhipu API 키 받기: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- 대화형 환경에서 `x zhipu init` 를 사용하여 설정을 초기화합니다. 설정은 로컬에 저장됩니다.
- `x zhipu --cfg apikey=<apikey>` 명령을 실행하여 액세스 apikey 를 추가합니다.
:::


## 예시

Zhipu AI 모델로 테스트

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x zhipu init](/ko/mod/zhipu/init.md) | 대화형 모드로 설정 초기화 |
| [x zhipu --cfg](/ko/mod/zhipu/--cfg.md) | apikey, model 등 설정 항목 관리 |
| [x zhipu --cur](/ko/mod/zhipu/--cur.md) | 현재 세션 기본값 관리 |
