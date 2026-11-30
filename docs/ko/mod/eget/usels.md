---
url: /ko/mod/eget/usels.md
---
# x eget usels

use 로 설치된 모든 기록(owner/repo 및 바이너리 이름) 나열, 헤더 포함 TSV

## 예시

모든 설치 기록 나열

```sh
x eget usels
```

설치 수 세기 (헤더 건너뛰기)

```sh
x eget usels | tail -n +2 | wc -l
```

특정 저장소로 필터링

```sh
x eget usels | grep ripgrep
```

## 사용법

```sh
x eget usels
```