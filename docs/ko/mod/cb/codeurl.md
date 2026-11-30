---
url: /ko/mod/cb/codeurl.md
---
# x cb codeurl

Codeberg 소스 URL 가져오기

## 예시

x-cmd/x-cmd 저장소 기본 브랜치의 README.md 원본 파일 URL 가져오기

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd
```

x-cmd/x-cmd 저장소 X 브랜치의 LICENSE/LICENSE.txt 원본 파일 URL 가져오기

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## 사용법

```sh
x cb codeurl <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | https://codeberg.org 로 시작하는 리소스 주소 |
