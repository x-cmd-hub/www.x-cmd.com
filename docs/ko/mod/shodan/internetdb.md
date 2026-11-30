---
url: /ko/mod/shodan/internetdb.md
---
# x shodan internetdb

Shodan 네트워크 데이터베이스에서 지정한 IP 주소의 정보 조회

## 예시

현재 호스트의 공인 IP에 대한 정보 조회

```sh
x shodan idb
```

8.8.8.8 에 대한 정보 조회

```sh
x shodan idb 8.8.8.8
```

## 사용법

```sh
x shodan internetdb|idb <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | IP를 제공하세요. IP를 제공하지 않으면 프로그램은 자동으로 `x shodan ip` 를 사용하여 현재 호스트의 외부 IP를 가져와 조회합니다. |
