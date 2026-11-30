---
url: /ko/mod/hub/cc.md
---
# x hub cc

클라우드에서 스크립트를 바이너리로 컴파일(Go, Gop, Zig 지원), 기본적으로 현재 디렉터리에 다운로드합니다

## 예시

클라우드에서 스크립트를 컴파일하고 바이너리를 현재 디렉터리에 다운로드합니다

```sh
x hub cc <file>
```

컴파일하고 지정된 경로로 출력

```sh
x hub cc -o <output_path> <file>
```

컴파일하고 시스템 경로에 설치

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## 사용법

```sh
x hub cc <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컴파일할 스크립트 파일 경로 |
