---
url: /ko/mod/scoop/cookbook-1.md
---

# x scoop - 강화된 Scoop 사용 경험

## 소개

`x scoop`은 Scoop을 기반으로 만든 강화된 Windows 패키지 관리 도구입니다. Scoop 자체도 Linux의 apt나 yum과 비슷한 강력한 패키지 관리자지만, `x scoop`은 한 걸음 더 나아가 더 쓰기 편하고 효율적인 사용 경험을 제공합니다.

## 주요 기능

::::ul
:::li 자동 다운로드
`x scoop`은 터미널을 오갈 필요 없이 Scoop의 설치, 업데이트, 제거 과정을 단순화합니다
:::

:::li 효율 향상
`scoop-search`를 통합해 소프트웨어 검색 속도를 크게 높이고 사용 경험을 한 단계 개선합니다
:::

:::li 미러 설정
국내 미러(예: Gitee)를 원클릭으로 설정해 다운로드 속도를 높입니다. 특히 중국 본토 사용자에게 유용합니다
:::

:::li 강력한 자동 완성
빠른 명령어 입력을 위한 지능형 명령어 완성을 제공합니다
:::

:::li 프록시 지원
네트워크 제한을 우회하기 위해 네트워크 프록시를 쉽게 설정하고 사용할 수 있습니다
:::

:::li 다기능 확장
`x scoop qs`(빠른 검색), `x scoop ls`(설치된 앱 목록), `x scoop config`(설정 관리) 등 풍부한 하위 명령어를 제공합니다
:::

:::li DuckDuckGo 검색 연동
DuckDuckGo로 Scoop 관련 자료를 편리하게 검색할 수 있습니다
:::

:::li AI 보조 검색
AI 모듈과 결합해 검색 결과를 요약하고 걸러내어 더 정확한 정보를 제공합니다
:::
::::

## 빠른 시작

### 설치

먼저 Scoop을 설치해야 합니다. 구체적인 설치 방법은 Scoop 공식 문서를 참고하세요. 설치가 끝나면 `x scoop`을 사용할 수 있습니다.

### 기본 사용법

`x scoop`에서 자주 쓰는 명령어는 다음과 같습니다:

::::ul
:::li 소프트웨어 설치
`x scoop install <package>` 예: `x scoop install 7zip`
:::

:::li 소프트웨어 업데이트
`x scoop update <package>` 또는 `x scoop update` 로 전체 소프트웨어를 업데이트
:::

:::li 소프트웨어 제거
`x scoop uninstall <package>`
:::

:::li 설치된 소프트웨어 목록
`x scoop ls` 또는 `x scoop list`
:::

:::li 소프트웨어 검색
`x scoop search <keyword>` 또는 더 빠른 `x scoop qs <keyword>`
:::

:::li 소프트웨어 정보 확인
`x scoop info <package>`
:::

:::li 설치 가능한 전체 소프트웨어 목록
`x scoop la`
:::

:::li 미러 관리
`x scoop mirror set gitee` (Gitee 미러 설정)
:::

:::li 프록시 설정
`x scoop config proxy http://your_proxy:port`
:::

:::li aria2 활성화/비활성화
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li DuckDuckGo 검색 사용
`x scoop : <keyword>` (예: `x scoop : 7zip`)
:::

:::li AI 보조 검색 사용
`x scoop :: <keyword>` (예: `x scoop :: bucket`)
:::
::::

### 고급 사용법

#### 설정 파일 사용하기

`x scoop`은 설정 파일을 지원합니다. `x scoop config` 명령으로 프록시, 미러 같은 설정을 관리할 수 있습니다.

#### 여러 Bucket 사용하기

Scoop은 여러 Bucket(소프트웨어 소스)을 지원합니다. `x scoop bucket add <bucket>` 로 새 Bucket을 추가한 뒤 새 Bucket에서 소프트웨어를 설치할 수 있습니다. 예를 들어: `x scoop bucket add extras`

#### 네이티브 Scoop 명령어 실행하기

네이티브 Scoop 명령어를 실행해야 한다면 `x scoop -- <scoop command>` 를 사용하면 됩니다. 예를 들어: `x scoop -- bucket list`

## 사용 예시

::::ul
:::li Gitee 미러로 7zip 설치
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li 프록시를 사용해 소프트웨어 설치
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li VSCode 빠르게 검색
```bash
x scoop qs vscode
```
:::

:::li DuckDuckGo로 Scoop Bucket 검색
```bash
x scoop : bucket
```
:::

:::li AI로 Scoop Bucket 정보 요약
```bash
x scoop :: bucket
```
:::
::::

## 요약

`x scoop`은 Scoop 사용을 크게 단순화하고 다양한 부가 기능을 제공해 효율과 사용 경험을 높입니다. 처음 접하는 분이든 경험이 풍부한 분이든 이점을 얻을 수 있습니다. 자세한 내용은 [x-cmd 공식 홈페이지](https://x-cmd.com)를 방문해 보세요.
