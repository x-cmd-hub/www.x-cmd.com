---
url: /ko/mod/moonshot.md
---
# x moonshot

Moonshot이 제공하는 AI 서비스를 사용합니다. Moonshot의 대형 모델은 Kimi라는 이름입니다


::: tip
- Moonshot API 키 받기: https://platform.moonshot.cn/console/api-keys
- 대화형 환경에서 `x moonshot init` 를 사용하여 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다.
- `x moonshot --cfg apikey=<apikey>` 를 실행하여 액세스 키를 추가할 수도 있습니다.
:::


## 예시

파일 내용을 중국어로 번역합니다

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

파일 내용을 중국어로 번역합니다 (별칭 사용)

```sh
@kimi --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

소비된 토큰 수를 계산합니다

```sh
x moonshot chat request --count --file ./abstract.cn.md "Translate to chinese"
```

모든 모델 나열

```sh
x moonshot model ls
```
## 소개



Moonshot 모듈은 x-cmd가 구동하는 Moonshot 모델 Kimi용 명령줄 도구로, 주로 posix shell, awk, curl로 동작합니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x moonshot init](/ko/mod/moonshot/init.md) | 대화형 모드로 설정을 초기화합니다 |
| [x moonshot --cur](/ko/mod/moonshot/--cur.md) | 현재 세션의 기본값 관리 |
| [x moonshot --cfg](/ko/mod/moonshot/--cfg.md) | apikey 등 설정 항목 관리 |
| [x moonshot chat](/ko/mod/moonshot/chat.md) | moonshot 과 대화합니다 |
| [x moonshot file](/ko/mod/moonshot/file.md) | 파일 관리 |
| [x moonshot balance](/ko/mod/moonshot/balance.md) | 계정 잔액 조회 |
| [x moonshot model](/ko/mod/moonshot/model.md) | 모델 조회 및 관리 |
