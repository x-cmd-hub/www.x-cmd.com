---
url: /ko/mod/ossinsight/trend.md
---
# x ossinsight trend

트렌딩 저장소 가져오기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | 트렌딩 저장소 목록 보기 |


### x ossinsight trend ls

트렌딩 저장소 목록 보기


- **예시**:

트렌딩 저장소 목록 보기 (기본 대화형 테이블)

```sh
x ossinsight trend ls
```

7일간의 트렌딩 저장소 가져오기

```sh
x ossinsight trend ls --period 7d
```

30일간의 트렌딩 저장소 가져오기

```sh
x ossinsight trend ls --period 30d
```

Python 언어로 필터링

```sh
x ossinsight trend ls --language python
```

트렌딩 저장소를 CSV 형식으로 표시

```sh
x ossinsight trend ls --csv
```

트렌딩 저장소를 JSON 형식으로 표시

```sh
x ossinsight trend ls --json
```

트렌딩 저장소 두 번째 페이지 가져오기

```sh
x ossinsight trend ls --page 2
```

- **사용법**:

```sh
x ossinsight trend ls
```