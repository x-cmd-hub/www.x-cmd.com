---
url: /ko/mod/weixin/parse.md
---
# x weixin parse

WeChat 메시지를 분석하고 미디어 파일을 자동으로 다운로드 및 복호화

## 예시

1행부터 10행까지의 메시지 레코드 분석

```sh
x weixin parse 1:10
```

5행부터 시작하는 메시지 레코드 분석

```sh
x weixin parse 5
```

## 사용법

```sh
x weixin parse <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 메시지 행 번호 범위 (start:end 또는 start 형식) |
