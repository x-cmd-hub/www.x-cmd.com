---
url: /ko/mod/git/cl.md
---
# x git cl

경량 클론, LFS 대용량 파일을 건너뜀 (GIT_LFS_SKIP_SMUDGE=1)


::: tip `cl`은 `clone`의 경량 버전으로 GIT_LFS_SKIP_SMUDGE=1을 설정해 LFS 파일 다운로드를 건너뜁니다.
대용량 파일 없이 저장소 코드를 빠르게 살펴볼 때 적합합니다.

LFS 파일을 포함한 완전한 클론이 필요하면 `clone`을 사용하세요.
:::


## 예시

예: GitHub 저장소를 경량 클론하고 LFS 건너뛰기

```sh
x git cl :gh/x-cmd/x-cmd
```

## 사용법

```sh
x git cl <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 경로 또는 URL (:gh/:gt/:gl 단축키 지원) |
| `#2` | 디렉터리 |
