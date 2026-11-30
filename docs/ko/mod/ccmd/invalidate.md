---
url: /ko/mod/ccmd/invalidate.md
---
# x ccmd invalidate

지정된 명령의 캐시를 무효화하며, 다음 실행 시 다시 생성됩니다

## 예시

예시: curl 명령의 캐시 삭제

```sh
x ccmd invalidate curl
```

예시: 인수가 있는 특정 명령의 캐시 삭제

```sh
x ccmd invalidate "curl https://api.example.com"
```

## 사용법

```sh
x ccmd invalidate|- <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 캐시를 무효화할 명령과 인수 |
