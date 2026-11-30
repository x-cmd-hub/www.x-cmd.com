---
url: /ko/mod/rfc.md
---
# x rfc

RFC 문서는 널리 쓰이는 인터넷 프로토콜, 절차, 프로세스, 개념을 다루며, 인터넷 표준과 관행에 관한 주요 문서 모음입니다.

## 예시

파이프로 연결할 때 기본 출력은 TSV이며 grep/awk 등에 그대로 전달할 수 있습니다

```sh
x rfc ls
```

Excel/pandas 가져오기용 CSV 출력

```sh
x rfc ls --csv
```

대화형 TUI에서 RFC 문서 둘러보기

```sh
x rfc ls --app
```

RFC 1003 문서 내용 보기

```sh
x rfc txt 1003
```

RFC 웹사이트에서 csv 검색

```sh
x rfc : csv
```

AI를 활용한 HTTP 프로토콜 검색

```sh
x rfc :: http protocol
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x rfc ls](/ko/mod/rfc/ls.md) | 모든 RFC 문서 나열하기 |
| [x rfc txt](/ko/mod/rfc/txt.md) | RFC 문서 보기 |
| [x rfc ddgo](/ko/mod/rfc/ddgo.md) | RFC 웹사이트에서 지정한 내용 검색 |
| [x rfc ddgoai](/ko/mod/rfc/ddgoai.md) | RFC 웹사이트에서 특정 내용을 검색하고 AI로 요약하기 |
