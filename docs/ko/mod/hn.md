---
url: /ko/mod/hn.md
---
# x hn

명령줄에서 Hacker News를 탐색합니다. 기본적으로 상위 게시물을 표시하며, o 와 u 로 HN 및 기사 링크를 열 수 있습니다

## 예시

예시: HN 상위 게시물 보기

```sh
x hn
```

예시: HN 최신 게시물 보기

```sh
x hn new
```

예시: HN 베스트 게시물 보기

```sh
x hn best
```

예시: HN 질문 게시물 보기

```sh
x hn ask
```

예시: HN 쇼 게시물 보기

```sh
x hn show
```

예시: HN 채용 게시물 보기

```sh
x hn job
```

예시: Hacker News에서 nodejs 검색

```sh
x hn : nodejs
```

예시: AI를 활용한 llama3 검색

```sh
x hn :: llama3
```

예시: ID가 12345인 게시물 보기

```sh
x hn item 12345
```

예시: 사용자 dang의 프로필 보기

```sh
x hn user dang
```

예시: 사용자 dang의 h-index 계산

```sh
x hn hi dang
```

예시: 상위 게시물 11-20을 JSON 형식으로 보기

```sh
x hn top --json 11,20
```

예시: 베스트 게시물을 미리보기 모드로 보기

```sh
x hn best --preview
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hn new](/ko/mod/hn/new.md) | HN 최신 게시물 표시 |
| [x hn top](/ko/mod/hn/top.md) | HN 상위 게시물 표시 |
| [x hn best](/ko/mod/hn/best.md) | HN 베스트 게시물 표시 |
| [x hn ask](/ko/mod/hn/ask.md) | HN 질문 게시물 표시 |
| [x hn show](/ko/mod/hn/show.md) | HN 쇼 게시물 표시 |
| [x hn job](/ko/mod/hn/job.md) | HN 채용 게시물 표시 |
| [x hn item](/ko/mod/hn/item.md) | 지정된 게시물의 내용 보기 |
| [x hn user](/ko/mod/hn/user.md) | 사용자 데이터 정보 보기 |
| [x hn hi](/ko/mod/hn/hi.md) | 사용자 h-index 계산 |
| [x hn init](/ko/mod/hn/init.md) | 대화형 모드로 설정 초기화 |
| [x hn cfg](/ko/mod/hn/cfg.md) | 데이터 저장 시간, 데이터 위치, 프록시 등 설정 항목을 관리합니다 |
| [x hn cur](/ko/mod/hn/cur.md) | 현재 세션 기본값 관리 |
| [x hn ddgo](/ko/mod/hn/ddgo.md) | DuckDuckGo를 사용하여 Hacker News 웹사이트에서 정보 검색 |
| [x hn ddgoai](/ko/mod/hn/ddgoai.md) | DuckDuckGo와 AI를 사용하여 Hacker News 웹사이트에서 정보 검색 |
