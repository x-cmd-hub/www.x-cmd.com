---
url: /ko/mod/theme/ls.md
---
# x theme ls

모든 테마 나열

## 예시

현재 모든 환경의 테마 정보 나열

```sh
x theme ls --info
```

모든 테마의 최신 버전 나열 (최신 테마 리소스를 다운로드하여 사용하며, 리소스는 기본적으로 1일 동안 캐시됩니다)

```sh
x theme ls --all --no-cache
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x theme ls --all](#x-theme-ls-all) | 모든 테마 나열 |
| [x theme ls --info](#x-theme-ls-info) | 현재 모든 환경의 테마 정보 나열 (기본 옵션) |


### x theme ls --all

모든 테마 나열


- **사용법**:

```sh
x theme ls --all|-a|all
```

### x theme ls --info

현재 모든 환경의 테마 정보 나열 (기본 옵션)


- **사용법**:

```sh
x theme ls --info|-i|info
```