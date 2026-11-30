---
url: /ko/mod/git/cookbook-1.md
---

# x git - Git 명령어 확장 도구

개발자 여러분, Git을 매일 다루시나요? `x git`은 기본 Git 위에 실용적인 기능을 더해 Git workflow를 더 효율적으로 만들어 줍니다.

## 빠른 시작

```sh
x git status          # 상태 보기
x git br              # 브랜치 보기
x git lg              # 커밋 히스토리 보기
```

## 자주 쓰는 작업 확장

번거로운 Git 작업에서 벗어나세요:

::::ul
:::li `x git undo`
스테이징이든 커밋이든 마지막 작업을 되돌려 간단히 롤백
:::

:::li `x git recent`
최근에 접근한 브랜치를 확인해 빠르게 전환
:::

:::li `x git clean`
인터랙티브 선택을 지원하는 미추적 파일 정리
:::
::::

## 인터랙티브 작업

fzf를 활용한 인터랙티브 선택:

```sh
x git add -p          # 인터랙티브 스테이징
x git br fz           # 인터랙티브 브랜치 선택
x git checkout fz     # 인터랙티브 체크아웃
```

## 커밋 템플릿

템플릿부터 시작해 커밋 메시지를 표준화합니다:

```sh
x git commit          # 템플릿으로 커밋
x git cm "fix: bug"   # 빠른 커밋
```

## 확장 로그

더 직관적인 커밋 히스토리를 봅니다:

```sh
x git lg
```

## 별칭 참고

| 명령어 | 설명 |
|---------|-------------|
| `x git st` | status |
| `x git br` | branch |
| `x git co` | checkout |
| `x git lg` | 확장 로그 |

::: tip
`x git`은 기본 Git 명령어와 완전히 호환됩니다. 확장 기능을 쓰든 기본 명령어를 쓰든 자유롭게 선택하세요.
:::
