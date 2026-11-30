---
url: /ko/mod/cosmo.md
---
# x cosmo

cosmo 시리즈 애플리케이션은 Cosmopolitan C Library로 컴파일된 소프트웨어 도구를 가리킵니다. Cosmopolitan은 Justine Tunney가 개발한 오픈 소스 프로젝트로, C/C++ 프로그램을 Windows, Linux, macOS 등 여러 운영체제에서 실행할 수 있는 범용 바이너리로 컴파일하는 것을 목표로 합니다. 가상 머신이나 인터프리터가 필요하지 않습니다.

Cosmopolitan 프로젝트에 대한 자세한 내용은 https://justine.lol/cosmopolitan/ 에서 확인하세요.


::: tip
"x cosmo &lt;bin&gt;"은(는) 기본적으로 APE 로더(첫 사용 시 자동으로 다운로드됨)를 사용하여 바이너리를 실행합니다. 이는 "x cosmo --aperun &lt;bin&gt;"과 동일합니다.
:::


## 예시

사용할 프로그램 대화형 선택

```sh
x cosmo
```

cosmo의 lua 사용

```sh
x cosmo lua
```

lua를 지정된 디렉터리에 설치

```sh
x cosmo -i lua <target directory>
```

TUI를 사용하여 현재 PATH 변수의 디렉터리 목록에서 디렉터리를 선택하고 해당 디렉터리에 `make`를 설치합니다

```sh
x cosmo -i make
```
## 소개



cosmo 모듈은 [Cosmopolitan Libc](https://github.com/jart/cosmopolitan) 로 빌드한 바이너리 파일을 빠르게 설치하고 활용하도록 돕기 위해 설계되었습니다.



:::info

Cosmopolitan Libc 는 Java 처럼 C 를 "한 번 빌드해서 어디서나 실행"하는 언어로 만듭니다. 단 인터프리터나 가상 머신이 필요 없다는 점이 다릅니다.

대신 기본 GCC 와 Clang 를 다시 설정해 POSIX 인증을 받은 폴리글랏 형식으로 출력하게 하고, Linux + Mac + Windows + FreeBSD OpenBSD + NetBSD + BIOS 에서 네이티브로 실행되며 가능한 한 가장 좋은 성능과 가장 작은 점유 공간을 얻습니다.

이는 전설적인 프로그래머 [Justin Tunney](https://justine.lol/) 가 만들었습니다. 그녀의 작품들을 보세요, 위엄하고도 절망적인 !

:::



이 모듈은 기본적으로 cosmo APE loader 를 사용해 바이너리 파일을 실행합니다:


- WINE, WSL 같은 환경에서 cosmo 바이너리를 직접 실행할 때 생기는 시작 문제를 피합니다
- 이 방식은 시작 시간이 더 짧습니다



게다가 이 모듈은 다음 기능도 제공합니다:


- 인터랙티브 UI: x cosmo 를 입력하면 모든 cosmo 바이너리를 인터랙티브 목록으로 보여 줘, 사용자가 더 편하게 찾고 입력 실수를 줄일 수 있습니다.
- 전역 설치: x cosmo -i 명령으로 loader 를 따로 지정하지 않고 바이너리를 /usr/bin 디렉터리에 설치할 수 있습니다.
- 모듈 통합: 일부 x-cmd 모듈은 cosmo 바이너리를 내장하고 있습니다. 예를 들어 `x make` 와 `x qjs` 로 make 와 qjs 의 cosmo 바이너리를 쓸 수 있습니다.

## 사용법

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 애플리케이션 이름 |
| `#2` | 프로그램 인수 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cosmo use](/ko/mod/cosmo/use.md) | 현재 사용자의 전역 환경에 도구 설치 |
| [x cosmo unuse](/ko/mod/cosmo/unuse.md) | 전역 환경에서 지정된 프로그램 사용을 취소 |
| [x cosmo --install](/ko/mod/cosmo/--install.md) | 애플리케이션을 지정된 디렉터리에 설치 |
| [x cosmo --ape](/ko/mod/cosmo/--ape.md) | APE 로더 사용 및 등록 |
| [x cosmo --run](/ko/mod/cosmo/--run.md) | cosmo 시리즈의 지정된 애플리케이션을 실행 |
| [x cosmo --add](/ko/mod/cosmo/--add.md) | 지정된 애플리케이션을 설치하고 배포 |
| [x cosmo --ll](/ko/mod/cosmo/--ll.md) | 사용 가능한 모든 애플리케이션 나열 |
| [x cosmo --ls](/ko/mod/cosmo/--ls.md) | 대화형 모드로 애플리케이션 나열 |
| [x cosmo --which](/ko/mod/cosmo/--which.md) | 지정된 애플리케이션의 설치 경로 가져오기 |
| [x cosmo --author](/ko/mod/cosmo/--author.md) | Cosmopolitan 작성자에 대한 자세한 정보 보기 |
