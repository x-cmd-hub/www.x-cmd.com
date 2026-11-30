---
url: /ko/mod/se.md
---
# x se

Stack Exchange 검색 및 둘러보기

## 예시

예: 'how to use jq' 관련 질문 검색

```sh
x se search "how to use jq"
```

예: Ask Ubuntu에서 bash 관련 질문 검색

```sh
x se :au "bash loop"
```

예: Stack Overflow에서 python json 검색

```sh
x se :so "python json"
```

예: ID가 75261408인 질문의 답변 가져오기

```sh
x se question 75261408
```

예: 질문 답변을 대화형으로 보기

```sh
x se question --app 75261408
```

예: 질문의 모든 답변 가져오기

```sh
x se question --showall 75261408
```

예: ID로 답변 가져오기

```sh
x se answer 75261409
```

예: 지원되는 모든 사이트 목록 보기

```sh
x se site ls
```

예: stackoverflow 사이트의 도메인 보기

```sh
x se site domain stackoverflow
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x se search](/ko/mod/se/search.md) | 특정 조건에 맞는 질문 검색 |
| [x se question](/ko/mod/se/question.md) | 질문의 답변 가져오기 |
| [x se answer](/ko/mod/se/answer.md) | 지정된 답변 가져오기 |
| [x se site](/ko/mod/se/site.md) | 사이트 목록 보기 |
| [x se ddgo](/ko/mod/se/ddgo.md) | DuckDuckGo를 사용하여 Stack Exchange 사이트에서 관련 정보 검색 |
