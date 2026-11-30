---
url: /ko/mod/mistral.md
---
# x mistral

Mistral이 제공하는 AI 서비스를 사용하기


::: tip
- mistral API 키 얻기: mistral: https://console.mistral.ai/api-keys/
- 대화형 환경에서는 `x mistral init` 로 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다.
- `x mistral --cfg apikey=<apikey>` 명령을 실행하여 API 키를 추가합니다.
:::


## 예시

파일 내용을 중국어로 번역하기

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

파일 내용을 중국어로 번역하기（alias 사용）

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

모든 모델 나열하기

```sh
x mistral model ls
```
## 소개

Mistral 모듈은 x-cmd가 구동하는 Mistral의 대형 모델용 명령줄 클라이언트로, 주로 posix shell, awk, curl로 동작합니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mistral init](/ko/mod/mistral/init.md) | 대화형 모드로 설정 초기화하기 |
| [x mistral --cur](/ko/mod/mistral/--cur.md) | 현재 세션 기본값 관리 |
| [x mistral --cfg](/ko/mod/mistral/--cfg.md) | apikey 등의 설정 항목 관리 |
| [x mistral chat](/ko/mod/mistral/chat.md) | mistral 과 대화하기 |
| [x mistral model](/ko/mod/mistral/model.md) | 모델 보기 및 관리 |
