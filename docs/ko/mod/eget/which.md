---
url: /ko/mod/eget/which.md
---
# x eget which

스냅 캐시된 바이너리의 전체 경로 찾기(압축 해제나 다운로드 없이 캐시된 경로만 반환)

## 예시

owner/repo 로 캐시 경로 조회

```sh
x eget which BurntSushi/ripgrep
```

이름만으로 조회 (owner 는 x install 로 자동 해석됨)

```sh
x eget which rg
```

짧은 접두사로 forge 지정

```sh
x eget which gh:cli/cli
```

owner/repo 로 캐시 경로 조회

```sh
x eget which BurntSushi/ripgrep
```

이름만으로 조회 (owner 는 x install 로 자동 해석됨)

```sh
x eget which rg
```

짧은 접두사로 forge 지정

```sh
x eget which gh:cli/cli
```

## 사용법

```sh
x eget which
```