---
url: /ko/mod/gh/codeurl.md
---
# x gh codeurl

GitHub 소스 URL 가져오기

## 예시

x-cmd/x-cmd 저장소의 기본 브랜치에 있는 README.md의 raw 파일 URL 가져오기

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

x-cmd/x-cmd 저장소의 X 브랜치에 있는 LICENSE/LICENSE.txt의 raw 파일 URL 가져오기

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

koalaman/shellcheck 저장소의 GitHub-Actions 위키 문서 raw 파일 URL 가져오기

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## 사용법

```sh
x gh codeurl <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | https://github.com 로 시작하는 리소스 주소 |
