---
url: /ko/mod/git/clone.md
---
# x git clone

모든 옵션을 지원하는 완전 클론. 클론 후 자동으로 gitconfig를 적용합니다


::: tip `clone`은 모든 기능을 갖춘 클론 명령으로 `git clone`의 모든 옵션을 지원합니다.
클론 후 자동으로 디렉터리로 이동하여 `x git config apply`를 실행합니다.

다양한 URL 단축형을 지원합니다:
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → 기본 소유자로 자동 완성
:::


## 사용법

```sh
x git clone <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 경로 또는 URL (:gh/:gt/:gl 단축키 지원) |
| `#2` | 디렉터리 |
