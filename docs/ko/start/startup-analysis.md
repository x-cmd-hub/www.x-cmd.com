---
url: /ko/start/startup-analysis.md
---

# 시작 과정 분석

## 로딩 과정

x-cmd는 `$HOME/.x-cmd.root/` 디렉터리에 설치됩니다.

::::ol
:::li shell 설정 파일 로딩
대화형 bash는 `$HOME/.bash_profile` 또는 `$HOME/.bashrc`를 읽는데, 그 안에는 다음이 들어 있습니다:
```bash
[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X" # x-cmd를 부팅합니다.
```
:::

:::li X 시작 파일
`$HOME/.x-cmd.root/X`는 버전을 설정하고 코드 디렉터리를 찾습니다:
- 기본 버전 `___X_CMD_VERSION_DEFAULT=latest`를 설정합니다
- `___X_CMD_ROOT`를 버전에 따른 실제 설치 디렉터리를 가리키도록 설정합니다
:::

:::li 버전 디렉터리 구조
- latest, alpha, beta, v1 등은 8자리 16진수 버전 디렉터리를 가리킵니다
- 소스 폴더의 X 파일이 xrc 모듈을 로드합니다
- 16진수 버전 번호는 코어 코드가 생성하며 버전을 정확히 표현합니다
:::
::::

## xrc 모듈

xrc 모듈이 실제 기능 로딩을 담당합니다:

::::ul
:::li 기본 로딩
필요한 함수와 코드를 로드합니다
:::

:::li 설정 로딩
사용자 설정 파일을 로드합니다
:::

:::li 대화형 환경 초기화
- 명령어 완성 기능을 로드합니다
- alias를 설정합니다
- 테마 모듈을 로드하고 설정합니다
:::
::::
