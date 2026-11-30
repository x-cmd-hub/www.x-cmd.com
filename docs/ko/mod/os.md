---
url: /ko/mod/os.md
---
# x os

이름, 아키텍처, 릴리스, 가동 시간, 부하 평균 등 운영체제 정보를 표시합니다.

hostname, CPU 엔디안, path 등 관련 모듈로의 바로가기도 제공합니다.


::: tip name_, arch_, uname_, uptime_ 변형은 x_ 변수로 값을 반환하여 효율적인
스크립팅이 가능합니다. getname_, getarch_ 변형은 캐시를 우회합니다.
:::

::: tip 'x os is'의 지원 매개변수: linux, darwin, win, wsl, termux, gitbash, sunos,
freebsd, openbsd, aix. 이 중 wsl은 WSL 환경(WSL_INTEROP 감지), termux는 Termux

안드로이드 터미널, gitbash는 Git Bash 환경(MSYSTEM 감지)을 확인하며, 나머지는

운영체제 이름과 일치하는지 확인한다(win은 CYGWIN/MSYS/MINGW/Windows 포함).
:::


## 예시

예: 현재 운영체제 이름 표시

```sh
x os name
```

예: 현재 아키텍처 표시

```sh
x os arch
```

테스트: 시스템이 Linux인지 확인 (0/1 반환)

```sh
x os is linux
```

테스트: WSL 환경에서 실행 중인지 확인

```sh
x os is wsl
```

예: 시스템 가동 시간 표시

```sh
x os uptime
```

예: 시스템 부하 평균 표시

```sh
x os loadavg
```

예: 운영체제 릴리스 정보 표시

```sh
x os release
```

예: 짧은 호스트 이름 표시 (hostname 모듈 사용)

```sh
x os hostname --short
```

예: 시스템 엔디안 표시 (cpu 모듈 사용)

```sh
x os endianness
```

예: PATH 변수 목록 표시 (path 모듈 사용)

```sh
x os path
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x os name](/ko/mod/os/name.md) | 현재 운영체제 이름 표시 |
| [x os name_](/ko/mod/os/name_.md) | x_ 변수로 운영체제 이름 반환 (캐시 사용, 스크립트용) |
| [x os getname_](/ko/mod/os/getname_.md) | x_ 변수로 운영체제 이름 반환 (캐시 없음, 직접 감지) |
| [x os arch](/ko/mod/os/arch.md) | 현재 시스템 아키텍처 표시 |
| [x os arch_](/ko/mod/os/arch_.md) | x_ 변수로 아키텍처 반환 (캐시 사용, 스크립트용) |
| [x os getarch_](/ko/mod/os/getarch_.md) | x_ 변수로 아키텍처 반환 (캐시 없음, 직접 감지) |
| [x os uname](/ko/mod/os/uname.md) | 현재 uname 값 표시 |
| [x os uname_](/ko/mod/os/uname_.md) | x_ 변수로 uname 반환 (캐시 사용, 스크립트용) |
| [x os is](/ko/mod/os/is.md) | 시스템이 지정된 유형과 일치하는지 확인하며 0 또는 1을 반환합니다 |
| [x os lsname](/ko/mod/os/lsname.md) | 지원되는 모든 운영체제 이름 목록 표시 |
| [x os lsarch](/ko/mod/os/lsarch.md) | 지원되는 모든 아키텍처 이름 목록 표시 |
| [x os lsuname](/ko/mod/os/lsuname.md) | 지원되는 모든 uname 값 목록 표시 |
| [x os release](/ko/mod/os/release.md) | 시스템 릴리스 상세 정보 표시 |
| [x os rname](/ko/mod/os/rname.md) | 시스템 릴리스 이름 표시 |
| [x os uptime](/ko/mod/os/uptime.md) | 시스템 가동 시간을 초 단위로 표시 |
| [x os uptime_](/ko/mod/os/uptime_.md) | x_ 변수로 가동 시간(초) 반환 (캐시 사용, 스크립트용) |
| [x os loadavg](/ko/mod/os/loadavg.md) | 시스템 부하 평균 표시 (1분, 5분, 15분) |
| [x os hostname](/ko/mod/os/hostname.md) | 시스템 호스트 이름 표시 (hostname 모듈 바로가기) |
| [x os path](/ko/mod/os/path.md) | PATH 환경 변수 목록 표시 (path 모듈 바로가기) |
| [x os cpu](/ko/mod/os/cpu.md) | CPU 정보 표시 (cpu 모듈 바로가기) |
