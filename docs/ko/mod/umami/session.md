---
url: /ko/mod/umami/session.md
---
# x umami session

세션 관련 작업

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | 웹사이트 세션 통계 가져오기 |


### x umami session stat

웹사이트 세션 통계 가져오기


- **예시**:

세션 통계 가져오기 (기본 대화형 테이블)

```sh
x umami session stat x-cmd
```

세션 통계를 JSON 형식으로 가져오기

```sh
x umami session stat x-cmd --json
```

시간 범위의 세션 통계 가져오기

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

국가별로 세션 통계 필터링

```sh
x umami session stat x-cmd --country CN
```

운영체제별로 세션 통계 필터링

```sh
x umami session stat x-cmd --os linux
```

브라우저별로 세션 통계 필터링

```sh
x umami session stat x-cmd --browser chrome
```

기기별로 세션 통계 필터링

```sh
x umami session stat x-cmd --device mobile
```

URL별로 세션 통계 필터링

```sh
x umami session stat x-cmd --url /page
```

리퍼러별로 세션 통계 필터링

```sh
x umami session stat x-cmd --referrer google.com
```

- **사용법**:

```sh
x umami session stat <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;websiteId&gt; |
