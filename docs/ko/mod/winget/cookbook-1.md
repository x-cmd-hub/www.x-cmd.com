---
url: /ko/mod/winget/cookbook-1.md
---

# x winget - 효율적인 Windows 패키지 관리자

## 소개

`x winget` 모듈은 Windows 에서 개발자와 시스템 관리자에게 효율적인 패키지 관리 방법을 제공합니다. WSL2 나 Git Bash 같은 터미널에서 돌아가므로, PowerShell 을 열지 않고도 `winget` 명령줄 도구로 Windows 프로그램을 설치하고 업데이트하고 제거할 수 있습니다. `x winget` 은 Windows 패키지 관리 절차를 단순화해 효율을 높이고, 개발 작업에 더 집중할 수 있게 해 줍니다.

## 주요 기능

`x winget` 은 다음 주요 기능을 제공합니다:

::::ul
:::li 매끄러운 연동
WSL2 나 Git Bash 터미널에서 winget 명령을 그대로 쓰면 터미널을 바꿀 필요가 없습니다
:::

:::li winget 명령 연동
winget 명령을 직접 호출해 소프트웨어를 빠르게 설치하고 업데이트하고 제거합니다
:::

:::li 미러 소스 설정
중국 본토 사용자를 위해 미러 소스 설정을 내장했고, USTC 같은 국내 미러로 원클릭 전환해 다운로드 속도를 높일 수 있습니다
:::

:::li 강력한 자동 완성
강력한 명령어와 파라미터 자동 완성을 제공해 사용자 경험을 높입니다
:::

:::li 프록시 설정
제한된 네트워크 환경에서 쓸 수 있도록 프록시 서버 설정을 지원합니다
:::

:::li 검색 기능
소프트웨어 정보를 찾는 데 DuckDuckGo 검색을 통합했습니다. 두 가지 검색 모드를 제공합니다:
- `x winget : <keyword>`: learn.microsoft.com 과 github.com/microsoft/winget-pkgs 에서 키워드 검색
- `x winget :: <keyword>`: DuckDuckGo 와 AI 모듈로 검색 결과를 요약하고 걸러냅니다
:::
::::

## 빠른 시작

### 소프트웨어 설치하기

`install` 또는 `add` 명령어로 소프트웨어를 설치합니다:

```bash
x winget install 7zip
```

이렇게 하면 `winget` 으로 7-Zip 이 설치됩니다. `-i` 또는 `--installed` 파라미터를 더하면 설치된 소프트웨어를 목록으로 보고, `-a` 또는 `--all` 파라미터를 더하면 쓸 수 있는 모든 소프트웨어를 목록으로 볼 수 있습니다.

### 미러 소스 관리하기

`mirror` 명령어로 `winget` 미러 소스를 관리합니다:

- USTC 미러 소스 설정하기:

```bash
x winget mirror set ustc
```

- 사용 가능한 모든 미러 소스 나열하기:

```bash
x winget mirror ls
```

- 현재 미러 소스 확인하기:

```bash
x winget mirror current
```

- 미러 소스 해제하기:

```bash
x winget mirror unset ustc  # USTC 미러 해제
x winget mirror unset all   # 모든 미러 소스 강제 초기화
```

### 프록시 설정하기

`proxy` 명령어로 `winget` 프록시를 설정합니다:

- 프록시 설정:

```bash
x winget proxy use http://127.0.0.1:8080
```

- 임시 프록시 설정 (현재 shell 에서만 유효):

```bash
x winget proxy try http://127.0.0.1:8080
```

### 설치된 소프트웨어 목록 보기

`ls` 또는 `list` 명령어로 설치된 소프트웨어를 목록으로 봅니다:

```bash
x winget ls
x winget ls -i # x winget ls --installed 와 동일
```

`la` 명령어로 쓸 수 있는 모든 소프트웨어를 목록으로 봅니다:

```bash
x winget la
```

### DuckDuckGo 검색 사용하기

`:` 또는 `::` 명령어로 DuckDuckGo 에서 검색합니다:

- 간단 검색:

```bash
x winget : 7zip
```

- AI 보조 검색:

```bash
x winget :: "winget source"
```

### 네이티브 winget 명령 실행하기

`--` 를 사용해 네이티브 `winget` 명령을 실행합니다:

```bash
x winget -- search notepad++
```

## 요약

`x winget` 모듈은 Windows 패키지를 관리하는 단순하면서도 강력한 인터페이스를 제공합니다. 이 기능들 덕분에 Windows 시스템의 소프트웨어를 더 효율적으로 관리할 수 있습니다. 자세한 내용은 [https://x-cmd.com](https://x-cmd.com) 을 방문해 보세요.
