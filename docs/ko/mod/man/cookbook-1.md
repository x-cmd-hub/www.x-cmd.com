---
url: /ko/mod/man/cookbook-1.md
---

# x man - 강화된 man 명령어

`x man` 명령어는 표준 `man` 명령어를 강화한 것으로, `fzf`를 이용한 모호 검색, `mankier`를 이용한 명령어 설명, tldr 페이지로의 직접 접근까지 지원해, man 페이지를 더 편리하게 조회하고 사용할 수 있는 경험을 제공합니다.

## 빠른 시작

```sh
x man ls          # ls 매뉴얼 보기
x man git         # git 매뉴얼 보기
```

## 기본 사용법

`x man` 명령어의 기본 사용법은 다음과 같습니다:

```bash
x man [OPTION] [keyword]
```

또는 더 간결한 문법을 쓸 수 있습니다:

```bash
x man :[keyword]
```

여기서 `keyword`는 찾고 싶은 명령어나 키워드입니다.

## 주요 기능

### 1. fzf를 이용한 모호 검색

`x man`은 기본적으로 `fzf`를 사용해 인터랙티브 man 페이지 목록을 제공하므로, 원하는 문서를 빠르게 찾기 쉽습니다. 파라미터 없이 `x man`을 실행해 직접 확인해 보세요:

```bash
x man
```

<!-- ![x man fzf](/ko/image/mod/xman_fzf.png)  *(실제 스크린샷으로 교체)* -->
*(`/image/mod/xman_fzf.png`을 실제 스크린샷 파일 경로로 교체하세요)*

### 2. tldr 페이지로의 직접 접근

`:` 접두사를 사용해 tldr 페이지를 빠르게 찾아보세요:

```bash
x man :ssh
```

`ssh` 명령어의 tldr 페이지가 바로 표시되며, 간결하고 명확한 명령어 사용법을 제공합니다.

### 3. mankier로 명령어 설명 보기

`--explain` 또는 `-e` 옵션을 사용하면 `mankier`로 더 자세한 명령어 설명을 얻을 수 있습니다:

```bash
x man -e ssh
```

`mankier`가 `ssh` 명령어를 설명해, 이해하기 쉬운 설명을 제공합니다.

### 4. 키워드로 man 페이지 검색하기

`-k` 옵션으로 man 페이지를 키워드 검색합니다:

```bash
x man -k disk
```

"disk"라는 키워드를 포함한 모든 man 페이지를 인터랙티브 UI로 나열합니다.

## 고급 사용법

### 사용자 지정 설정 (향후 기능, 계획 중)

향후 버전에서는 `fzf` 테마 지정이나 그 밖의 개인화 설정 같은 사용자 지정 설정을 지원할 수 있습니다.

## 요약

`x man` 명령어는 `fzf`와 `mankier` 같은 도구를 통합해 man 페이지를 찾고 사용하는 효율을 크게 높여 줍니다. 명령어 문서를 빠르게 찾아보든, 명령어 사용법을 깊이 이해하든 `x man`이 편리한 해법을 제공합니다.
더 자세한 정보는 [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man)을 방문해 보세요
