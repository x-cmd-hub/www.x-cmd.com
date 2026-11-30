---
url: /ko/mod/umami/event.md
---
# x umami event

이벤트 데이터 가져오기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | 지정된 시간 범위의 웹사이트 이벤트 및 필드 키 레코드 수 가져오기 |
| [x umami event field](#x-umami-event-field) | 지정된 시간 범위의 웹사이트 필드 키 및 값 레코드 수 가져오기 |
| [x umami event stat](#x-umami-event-stat) | 지정된 시간 범위의 웹사이트 이벤트, 필드, 레코드 요약을 가져오기 |


### x umami event ls

지정된 시간 범위의 웹사이트 이벤트 및 필드 키 레코드 수 가져오기


- **예시**:

이벤트 목록 가져오기 (기본 대화형 테이블)

```sh
x umami event ls x-cmd
```

이벤트를 CSV 형식으로 가져오기

```sh
x umami event ls x-cmd --csv
```

이벤트를 JSON 형식으로 가져오기

```sh
x umami event ls x-cmd --raw
```

시간 범위의 이벤트 가져오기

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

이벤트 이름으로 필터링

```sh
x umami event ls x-cmd --event pageview
```

- **사용법**:

```sh
x umami event ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;workflow_id&gt; |


### x umami event field

지정된 시간 범위의 웹사이트 필드 키 및 값 레코드 수 가져오기


- **예시**:

이벤트 필드 통계 가져오기 (기본 대화형 테이블)

```sh
x umami event field x-cmd
```

필드 통계를 CSV 형식으로 가져오기

```sh
x umami event field x-cmd --csv
```

필드 통계를 JSON 형식으로 가져오기

```sh
x umami event field x-cmd --raw
```

시간 범위의 필드 통계 가져오기

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **사용법**:

```sh
x umami event field <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;workflow_id&gt; |


### x umami event stat

지정된 시간 범위의 웹사이트 이벤트, 필드, 레코드 요약을 가져오기


- **예시**:

이벤트 통계 요약 가져오기

```sh
x umami event stat x-cmd
```

통계를 JSON 형식으로 가져오기

```sh
x umami event stat x-cmd --json
```

시간 범위의 통계 가져오기

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **사용법**:

```sh
x umami event stat <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;workflow_id&gt; |
