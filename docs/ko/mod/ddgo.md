---
url: /ko/mod/ddgo.md
---
# x ddgo

인터넷 검색 엔진 DuckDuckGo CLI

## 예시

예시: bash 관련 정보 검색

```sh
x ddgo bash
```

예시: bash 검색 결과 상위 10개 가져오기

```sh
x ddgo --top 10 bash
```

예시: AI가 요약한 bash 검색 결과

```sh
x ddgo --ai bash
```

예시: x-cmd.com에서 jq를 검색하고 JSON으로 출력

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

예시: python tutorial 검색 결과 5개 가져오기

```sh
x ddgo dump --top 5 python tutorial
```

예시: 대화형 UI에서 검색 결과 보기

```sh
x ddgo dump --app linux commands
```
## 소개

ddgo 모듈은 인터넷 검색 엔진 DuckDuckGo 를 위한 CLI 도구입니다

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ddgo dump](/ko/mod/ddgo/dump.md) | 검색하고 결과 보기 |
| [x ddgo --ai](/ko/mod/ddgo/--ai.md) | AI를 사용하여 가장 관련성 높은 답변을 선택하고 내용을 요약 |
| [x ddgo init](/ko/mod/ddgo/init.md) | 대화형 모드로 프록시 설정 초기화 |
| [x ddgo --cfg](/ko/mod/ddgo/--cfg.md) | 프록시 관리 |
