---
url: /ko/mod/ccmd/which.md
---
# x ccmd which

지정된 명령의 캐시 파일 경로 보기

## 예시

예시: curl 명령의 캐시 경로 보기

```sh
x ccmd which curl
```

예시: 인수가 있는 명령의 캐시 경로 보기

```sh
x ccmd which "curl https://api.example.com"
```

## 사용법

```sh
x ccmd which <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 캐시 경로를 조회할 명령과 인수 |
