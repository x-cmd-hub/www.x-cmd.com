---
url: /ko/mod/slash/run.md
---
# x slash run

x agent request 를 통해 지정한 slash command 실행하기

## 예시

예시: 설명을 담아 review 실행하기

```sh
x slash run review "Check the changes in this PR"
```

예시: 설명 문장을 담아 직접 실행하기

```sh
/review "Check the changes in this PR"
```

예시: review 의 메타 정보 표시하기

```sh
/review --info
```

예시: review 의 전체 내용 표시하기

```sh
/review --cat
```

## 사용법

```sh
x slash run [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | slash command 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--info` | 실행하지 않고 slash command의 메타 정보를 표시하기 |
| `--cat` | 실행하지 않고 slash command의 전체 내용을 표시하기 |
| `--debug` | 디버그 모드를 켜고 JSON 파싱과 이벤트 로그를 실시간으로 출력하기 |
| `--quick` | 가능한 한 빠르게, 사고 과정을 줄입니다 |
