---
url: /ko/mod/gl/codeurl.md
---
# x gl codeurl

GitLab 소스 URL 가져오기

## 예시

x-cmd/x-cmd 저장소의 기본 브랜치에 있는 README.md 원본 파일 URL 가져오기

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd
```

x-cmd/x-cmd 저장소의 X 브랜치에 있는 LICENSE/LICENSE.txt 원본 파일 URL 가져오기

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## 사용법

```sh
x gl codeurl <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | https://gitlab.com 로 시작하는 리소스 주소 |
