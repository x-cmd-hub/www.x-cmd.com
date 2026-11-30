---
url: /ko/mod/env/exec.md
---
# x env exec

지정한 pkg 애플리케이션으로 실행 파일을 실행한다

## 예시

node v18.12.0을 사용하여 helloworld.js 파일 실행

```sh
x env exec node=v18.12.0 -- node helloworld.js
```

## 사용법

```sh
x env exec <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 실행 파일 경로 |
