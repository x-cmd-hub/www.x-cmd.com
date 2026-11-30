---
url: /ko/mod/mankier.md
---
# x mankier

ManKier API를 통해 ManKier man 페이지를 검색하고 탐색하는 명령줄 클라이언트 도구입니다. ManKier에 대한 자세한 내용은 https://www.mankier.com/about 에서 확인하세요

## 예시

"예: tar 명령과 옵션 설명"

```sh
x mankier explain "tar -czvf"
```

"예: 'jq -cr' 명령 옵션 설명"

```sh
x mankier explain jq -cr
```

"예: 'ls'로 시작하는 man 페이지 검색"

```sh
x mankier query ls
```

"예: 대화형 UI로 regex 관련 man 페이지 검색"

```sh
x mankier query --app regex
```

"예: jq.1의 상세 man 페이지 가져오기"

```sh
x mankier page jq.1
```

"예: DDGo로 ManKier 사이트에서 nvme 검색"

```sh
x mankier : nvme
```

"예: tar man 페이지에서 NAME 섹션 내용 가져오기"

```sh
x mankier section NAME tar
```

"예: tar man 페이지의 모든 참조 링크 가져오기"

```sh
x mankier ref tar
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mankier explain](/ko/mod/mankier/explain.md) | shell 명령 설명하기 |
| [x mankier query](/ko/mod/mankier/query.md) | man 페이지 검색하기 |
| [x mankier page](/ko/mod/mankier/page.md) | man 페이지 세부 정보 가져오기 |
| [x mankier section](/ko/mod/mankier/section.md) | man 페이지의 섹션 내용 가져오기 |
| [x mankier ref](/ko/mod/mankier/ref.md) | man 페이지로 들어오고 나가는 모든 연결 가져오기 |
| [x mankier ddgo](/ko/mod/mankier/ddgo.md) | DuckDuckGo를 사용해 ManKier 웹사이트의 관련 정보 검색하기 |
