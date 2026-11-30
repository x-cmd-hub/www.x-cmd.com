---
url: /ko/mod/pixi.md
---
# x pixi

Pixi는 conda 생태계를 기반으로 한 크로스 플랫폼 다국어 패키지 관리자이자 워크플로 도구입니다. 공식 웹사이트는 https://prefix.dev/ 입니다.

이 모듈은 먼저 현재 환경에서 사용할 수 있는 PixiJS 설치를 찾아 사용합니다. 없으면 자동으로 `x pixi --install`를 실행하여 설치하고 활성화합니다.

이 모듈의 주 목적은 Pixi를 설치하고 사용하는 사용자 경험을 최적화하는 것입니다. 예를 들어 중국 사용자의 다운로드 속도를 개선하기 위해 Codeberg의 Pixi 미러를 사용합니다.

또한 설치 가능한 Pixi 패키지를 대화형으로 검색하고 미리 볼 수 있는 `la` 명령과, `use` 및 `unuse` 같은 x-cmd 스타일 명령을 제공하여 현재 사용자 환경의 전역 패키지를 관리합니다.

## 예시

사용자 환경에 fish 셸과 jq를 설치합니다. `pixi global install fish jq`와 동일합니다.

```sh
x pixi use fish jq
```

사용자 환경의 패키지와 종속성을 나열합니다.

```sh
x pixi use ls
```

대화형 앱을 사용해 사용 가능한 모든 패키지를 검색합니다

```sh
x pixi
```

pixi를 사용해 yq 명령을 전역으로 설치합니다

```sh
x pixi g install yq
```

현재 사용자 환경에서 pixi를 활성화합니다.

```sh
x pixi --activate
```

현재 사용자 환경에서 pixi를 활성화합니다.

```sh
x pixi --deactivate
```

pixi 설치(기본적으로 최신 버전)

```sh
x pixi --upgrade
```

pixi 설치(기본적으로 최신 버전)

```sh
x pixi --install
```
## 소개



`x pixi` 모듈은 x-cmd 팀이 posix shell로 구현한 pixi 명령어 강화 도구입니다. pixi 명령어의 설치와 사용 경험을 다음과 같이 개선합니다:
1. advise에 자동 완성 기능을 제공합니다. 중국에 있는 사용자에게는 advise의 현지화 버전도 제공합니다.
2. 중국에 있는 사용자는 Github 접근 시 네트워크 문제를 고려해, Codeberg의 미러를 사용해 pixi를 빠르게 내려받고 설치할 수 있도록 합니다.
3. 문서 검색 기능을 제공합니다. 명령줄에서 pixi.sh 웹사이트의 문서 내용을 검색할 수 있어, 원하는 pixi 명령어 문서를 빠르게 얻을 수 있습니다.
4. `la` 명령어를 제공합니다. 인터랙티브 환경에서 `fzf`를 인터랙티브 프레임워크로 사용해, 필요한 소프트웨어를 빠르게 찾고 정보를 확인할 수 있게 합니다.



## prefix-dev/pixi



[`pixi`](https://github.com/prefix-dev/pixi)는 [prefix-dev 팀](https://github.com/prefix-dev)이 Rust로 개발한 패키지 및 워크플로 관리 도구입니다. Python, Git, Vim, jq 등 다양한 소프트웨어 도구를 내려받아 설치하고, 프로젝트 환경, 의존성, 작업 등을 관리할 수 있습니다.



Conda 생태계를 기반으로 한 `pixi`는 Conda와 PyPI 생태계 모두와 호환됩니다. Conda와 비교하면 `pixi`는 단일 실행 파일로 컴파일되어 의존성 해석과 패키지 설치가 더 빠르고, 메모리 사용량이 적으며, 프로젝트 관리 기능이 더 충실합니다. 가볍고 효율적인 솔루션을 찾는 Conda 사용자에게 탁월한 선택지입니다.

## 사용법

```sh
x pixi [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `pixi` 하위 명령이나 옵션을 확장합니다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pixi unuse](/ko/mod/pixi/unuse.md) | 사용자 환경에서 소프트웨어 패키지를 제거하는 것. `x pixi use rm` 또는 `pixi global uninstall`과 동일합니다. |
| [x pixi use](/ko/mod/pixi/use.md) | 사용자 환경의 소프트웨어 패키지를 관리합니다. 기본적으로 `x pixi use add <pkg> [pkg...]` 또는 `pixi global install <pkg> [pkg...]` 실행과 동일합니다. |
| [x pixi --install](/ko/mod/pixi/--install.md) | 지정된 버전의 pixi를 설치합니다 |
| [x pixi --uninstall](/ko/mod/pixi/--uninstall.md) | pixi를 제거하고 관련 데이터(HOME 디렉터리의 .pixi 디렉터리)를 삭제합니다. |
| [x pixi --activate](/ko/mod/pixi/--activate.md) | pixi를 활성화하여 전역으로 설치된 소프트웨어를 직접 실행할 수 있게 합니다 |
| [x pixi --deactivate](/ko/mod/pixi/--deactivate.md) | pixi가 비활성화된 상태에서는 새로 시작한 셸이 PATH 같은 pixi 환경 변수를 자동으로 로드하지 않습니다. 따라서 pixi를 통해 전역으로 설치한 소프트웨어에 접근할 수 없게 됩니다. |
| [x pixi --upgrade](/ko/mod/pixi/--upgrade.md) | pixi를 최신 버전으로 업데이트합니다. |
| [x pixi la](/ko/mod/pixi/la.md) | pixi가 지원하는 패키지를 나열합니다 |
| [x pixi ddgo](/ko/mod/pixi/ddgo.md) | pixi.sh 웹사이트에서 지정된 내용을 검색합니다 |
| [x pixi --](/ko/mod/pixi/--.md) | pixi 명령을 직접 실행합니다 |
