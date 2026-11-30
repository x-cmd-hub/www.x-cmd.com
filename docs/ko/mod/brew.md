---
url: /ko/mod/brew.md
---
# x brew

macOS 및 Linux 패키지 관리를 위한 강화된 Homebrew 명령 래퍼.

패키지 설치와 목록 조회,

미러, 프록시, 분석 관리를 위한 편리한 하위 명령을 제공합니다.

## 예시

예: TUI 애플리케이션으로 설치할 소프트웨어 선택

```sh
x brew
```

예: brew로 여러 패키지 설치

```sh
x brew install curl wget git
```

예: 설치된 모든 패키지 나열

```sh
x brew ls
```

예: 설치 가능한 모든 Homebrew cask 나열

```sh
x brew lr --casks
```

예: Homebrew에 대해 칭화 대학교 소스 설정

```sh
x brew mirror set tuna
```

예: 개인정보 위험을 줄이기 위해 brew 분석 끄기

```sh
x brew analytics off
```
## 소개



brew 모듈은 명령줄에서 Homebrew 사용 경험을 개선하는 데 초점을 맞춥니다. Homebrew 다운로드 소스 변경, 프록시 설정, 다운로드 데이터 조회 같은 편리한 기능을 추가로 제공합니다.



## Homebrew 분석을 끄고 프라이버시 보호하기



Homebrew 은 기본적으로 소프트웨어 설치, 삭제, 업데이트 같은 [이용 데이터를 수집합니다](https://docs.brew.sh/Analytics). 소프트웨어 설치와 사용 경험을 더 잘 최적화하기 위해서입니다. 프라이버시를 지키기 위해 이 기능을 끄는 것을 권합니다.


```bash
x brew a off
```



## 확장 기능


1. `x brew mirror` : Homebrew 미러 소스를 관리하고 Alibaba, Tsinghua, USTC 같은 미러 사이를 쉽게 전환하도록 돕습니다.
2. `x brew proxy` : mirror 와 달리 proxy 는 Homebrew 프록시를 설정하는 용도입니다. 전역 프록시나 현재 Shell 세션에만 유효한 프록시를 설정할 수 있습니다.
3. `x brew analytics data` :
   - [Homebrew Formulae](https://formulae.brew.sh/analytics/) 사이트를 통해 Homebrew 공식 통계의 소프트웨어 다운로드 데이터를 가져옵니다.
   - `--json|--csv` 파라미터로 JSON 이나 CSV 형식으로 데이터를 출력할 수 있습니다.
   - 기본적으로 x-cmd 전용 CSV 앱이 TUI 형식으로 열려, 다운로드 수가 많은 순으로 정렬된 테이블로 데이터를 보여 줍니다.
4. `x brew` | `x brew analytics` : 입력하지 않고 `x brew` 나 `x brew analytics` 를 실행하면 인터랙티브 UI 로 설치할 앱을 고르고 다운로드 수를 볼 수 있습니다.

## 사용법

```sh
x brew
```