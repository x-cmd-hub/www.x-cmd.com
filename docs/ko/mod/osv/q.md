---
url: /ko/mod/osv/q.md
---
# x osv q

지정된 패키지와 버전의 취약점 조회

## 예시

지정된 소프트웨어 버전의 취약점 조회

```sh
x osv q -p jq -v 1.7.1
```

지정된 소프트웨어의 취약점 조회

```sh
x osv q -p OSS-Fuzz,jq
```

지정된 커밋과 관련된 취약점 조회

```sh
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## 사용법

```sh
x osv q|query [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-p`, `--pkg` |  | 패키지 지정 |
| `-c`, `--commit` |  | 커밋 지정 |
| `-v`, `-version` |  | 버전 지정 |
