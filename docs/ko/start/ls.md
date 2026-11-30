---
url: /ko/start/ls.md
---

# ls -- 파일 탐색

파일 탐색과 관리는 자주 하는 작업입니다. yazi, eza, lf, ranger 등을 포함하는 데다, x-cmd는 shell/awk에만 의존하는 `ls`와 `stat`을 직접 개발했으며, fzf를 기반으로 한 `ll`도 제공합니다.

도구마다 잘 맞는 상황이 다릅니다 - 실제 필요에 맞춰 고르세요.

## x-cmd 모듈

::::ul
:::li ls 모듈
- shell/awk에만 의존하고 서드파티 의존성이 없습니다
- 1MB짜리 x-cmd 코어 패키지만 있어도 쓸 수 있습니다
- Java 프로젝트 소스 트리처럼 깊게 중첩된 디렉터리 탐색에 잘 맞습니다
:::

:::li stat 모듈
- shell/awk에만 의존합니다
- 파일의 자세한 상태를 볼 수 있습니다
:::

:::li ll 모듈
- fzf에 의존합니다(자동 다운로드)
- 큰 폴더에서 파일을 검색하고 찾는 데 잘 맞습니다
- 방향키로 빠르게 이동할 수 있습니다
- 범용 도구(jq, yq, bat 등)로 데이터를 미리 볼 수 있습니다
:::
::::

## pkg 도구

### eza

eza는 exa의 후속작으로 Rust로 작성됐고, 여러 탐색 모드를 지원합니다.

```bash
x eza
```

```bash
x env use eza
eza
```

### yazi

```bash
x yazi
```

Rust로 작성된 터미널 파일 관리자입니다.

### lf

```bash
x lf
```

또는

```bash
x env use lf
lf
```

### ranger

Python으로 작성된 파일 관리자입니다.

## 평범한 파일 찾기

- **find**: 전통적인 검색 명령어
- **fd**: find보다 쓰기 편한 대안
- **rg**: 파일 내용을 재귀적으로 검색

## 디렉터리 트리 만들기

### tree 명령어

```bash
x cosmo tree
```

### eza --tree

```bash
x eza --tree
x eza -T
```

## 요약

도구마다 잘 맞는 상황이 다릅니다:

| 상황 | 권장 도구 |
|----------|------------------|
| 가벼운 탐색 | ls, stat |
| 대량의 파일 검색 | ll |
| 현대적인 목록 표시 | eza |
| 완전한 파일 관리자 | yazi, lf, ranger |
| 디렉터리 트리 | tree, eza -T |
| 파일 찾기 | fd, rg |

x-cmd는 설치 장벽을 낮춰 사용자가 상황에 맞는 도구를 더 자유롭게 고를 수 있게 합니다.
