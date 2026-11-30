---
url: /ko/mod/choco/cookbook-1.md
---

# x choco - Chocolatey 로 Windows 패키지 관리를 단순하게

## 소개

`x choco` 모듈은 Windows 시스템 개발자와 관리자를 위해 설계된 명령줄 도구입니다. 강력한 Chocolatey 패키지 관리자를 활용해 Windows 소프트웨어의 설치, 업데이트, 삭제를 단순하게 만듭니다. `x choco` 는 PowerShell 로 전환하지 않고 WSL2 나 Git Bash 같은 환경에서 그대로 동작해 작업 효율을 높여 줍니다.


## 주요 기능

`x choco` 는 다음 핵심 기능을 제공합니다:

::::ul

::: li **패키지 설치**
Chocolatey 피드나 로컬 `nuspec` / `nupkg` 파일에서 패키지를 설치할 때는 `install` 을 씁니다.

```bash
# Chocolatey 소스에서 패키지 설치
x choco install <package_name>

# 로컬 nuspec 파일에서 설치
x choco install <path/to/nuspec>

# 로컬 nupkg 파일에서 설치
x choco install <path/to/nupkg>
```
:::

::: li **삭제**
패키지 하나나 여러 개를 제거할 때는 `uninstall` 을 씁니다(`all` 도 있지만 주의해서 쓰세요).

```bash
# 패키지 하나 삭제
x choco uninstall <package_name>

# 여러 패키지 삭제
x choco uninstall <package_name1> <package_name2> ...

# 모든 패키지 삭제 (신중히 사용하세요!)
x choco uninstall all
```
:::

::: li **프록시 설정**
`x choco proxy` 로 제한된 네트워크에서 쓸 HTTP/HTTPS 프록시를 설정합니다.

```bash
# 프록시 설정 (예시)
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **관리자 권한 실행**
Chocolatey 작업을 관리자 권한으로 실행해야 할 때는 `x choco admin` 을 씁니다.

```bash
# 관리자 권한으로 패키지 설치
x choco admin install <package_name>
```
:::

::: li **네이티브 `choco` 투어**
`x choco -- <choco_command>` 는 기본 Chocolatey CLI 로 넘겨 모든 기능을 그대로 쓸 수 있게 합니다.

```bash
# 네이티브 choco search 명령 실행
x choco -- search <keyword>
```
:::

::::


## 고급 사용법

### 설정 파일

(이 절은 설정 파일에 관한 설명, 예를 들어 기본 소스를 지정하는 방법이나 환경별로 여러 설정 파일을 관리하는 방법을 보충할 수 있습니다.)


### 자동 완성 힌트

`x choco` 는 명령어 완성을 제공해 사용자가 명령어와 인자를 빠르게 입력하기 편하게 합니다. (이 절은 자동 완성 힌트를 켜는 방법을 보충할 수 있습니다.)


## 사용 예시

`x choco` 의 사용 예시입니다:

::::ul

::: li Git 설치

```bash
x choco install git
```
:::

::: li Node.js 삭제

```bash
x choco uninstall nodejs
```
:::

::: li "python" 이 들어 있는 패키지 검색

```bash
x choco -- search python
```
:::

::: li 관리자 권한으로 Chocolatey 업데이트

```bash
x choco admin upgrade chocolatey
```
:::

::::


## 요약

`x choco` 모듈은 Chocolatey 사용을 단순하게 만들어 Windows 시스템 패키지 관리 효율을 크게 높여 줍니다. 사용하기 쉬우면서 강력하고, Windows 개발자와 시스템 관리자에게 안성맞습니다. 자세한 내용은 [https://x-cmd.com](https://x-cmd.com) 을 방문해 보세요.
