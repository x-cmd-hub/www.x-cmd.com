---
url: /ko/mod/git/ci.md
---
# x git ci

저장소의 변경 사항을 기록하며 AI 생성 커밋 메시지를 선택적으로 사용할 수 있습니다


::: tip `-m` 없이 호출하면 `git diff`를 바탕으로 Conventional Commits 규격의 커밋 메시지를
AI가 자동으로 생성합니다.

`-m`을 지정하면 해당 메시지를 사용하며, 나머지 인자는 네이티브 `git commit`에 그대로 전달됩니다.
:::


## 예시

예: AI 로 커밋 메시지 자동 생성(git diff 기반)

```sh
x git ci
```

예: 지정한 메시지로 커밋

```sh
x git ci -m 'feat: add user login'
```

예: -m 과 --author 함께 사용

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## 사용법

```sh
x git ci|commit <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `git commit` 옵션을 확장합니다(--amend, --author, -S 등) |
