---
url: /ko/mod/termux.md
---
# x termux

Android를 위한 종합적인 Termux 유틸리티. 기능:
- 패키지 관리 (pkg 래퍼)
- 시스템 속성 보기 (getprop 래퍼)
- Termux:API 통합 (sms, 배터리, 볼륨 등)
- PRoot 배포판 관리 (루트 없이 Linux 배포판 실행)



참고: Termux:API 기능을 사용하려면 Termux:API 앱과 termux-api 패키지를 설치해야 합니다.


::: tip 단축키:
- m = x termux (기본 별칭)
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## 예시

termux 환경에서 x-cmd는 기본적으로 m을 x termux의 약자로 사용합니다. m은 machine의 첫 글자입니다

```sh
m
```

Ubuntu 배포판 설치

```sh
x termux pd install ubuntu
```

Ubuntu 배포판에서 bash 실행

```sh
x termux prun ubuntu bash
```

SMS 내용 읽기 및 목록 보기

```sh
x termux sms ls
```

텍스트 메시지 보내기

```sh
x termux sms send -n <telephone number> <content>
```

입력한 텍스트를 읽어주기

```sh
x termux say <read content>
```

장치를 지정한 시간(밀리초 단위) 동안 진동시킵니다(기본값 200밀리초).

```sh
x termux vibrate <number>
```

termux 환경에서 x-cmd는 기본적으로 m을 x termux의 약자로 사용합니다. m은 machine의 첫 글자입니다

```sh
m
```

Ubuntu 배포판 설치

```sh
x termux pd install ubuntu
```

Ubuntu 배포판에서 bash 실행

```sh
x termux prun ubuntu bash
```

SMS 내용 읽기 및 목록 보기

```sh
x termux sms ls
```

텍스트 메시지 보내기

```sh
x termux sms send -n <telephone number> <content>
```

입력한 텍스트를 읽어주기

```sh
x termux say <read content>
```

장치를 지정한 시간(밀리초 단위) 동안 진동시킵니다(기본값 200밀리초).

```sh
x termux vibrate <number>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x termux pkg](/ko/mod/termux/pkg.md) | Termux pkg 명령의 강화 버전. |
| [x termux info](/ko/mod/termux/info.md) | Termux 관련 정보를 출력합니다. termux-info 명령 출력을 보기 좋게 정리합니다. |
| [x termux prop](/ko/mod/termux/prop.md) | Termux의详细系统属性信息(거의 천 개 항목)를 출력합니다. getprop 명령 출력을 보기 좋게 정리합니다. |
| [x termux vibrate](/ko/mod/termux/vibrate.md) | 장치를 지정한 시간(밀리초 단위) 동안 진동시킵니다(기본값 200밀리초). |
| [x termux change-repo](/ko/mod/termux/change-repo.md) | Termux 소프트웨어 소스 미러를 변경하여 패키지 다운로드를 빠르게 하거나 연결 문제를 해결합니다. |
| [x termux say](/ko/mod/termux/say.md) | 시스템 음성 엔진을 호출하여 지정된 텍스트를 읽어줍니다. |
| [x termux battery](/ko/mod/termux/battery.md) | 배터리 상태 보기 |
| [x termux sms](/ko/mod/termux/sms.md) | 모바일 SMS 관리. |
| [x termux vol](/ko/mod/termux/vol.md) | Android 기기의 볼륨 수준(미디어 볼륨, 통화 볼륨 등)을 가져오거나 설정합니다. |
| [x termux open](/ko/mod/termux/open.md) | 파일 또는 네트워크 링크를 엽니다. 파일 관리자나 브라우저를 열고 관련 리소스를 표시할 수 있는 것은 Termux에서 사용 중일 때뿐입니다. |
| [x termux browse](/ko/mod/termux/browse.md) | 네트워크 링크를 엽니다. 브라우저를 열고 페이지로 이동할 수 있는 것은 Termux에서 사용 중일 때뿐입니다. |
| [x termux prepare](/ko/mod/termux/prepare.md) | Termux에서 x-cmd가 더 잘 동작하도록 필요한 패키지를 설치합니다 |
| [x termux proot](/ko/mod/termux/proot.md) | 사용자 공간에서 구현된 `chroot`로, 비권한 사용자도 Termux 안에서 Linux 배포판이나 격리된 파일 시스템을 실행할 수 있습니다. |
| [x termux proot-distro](/ko/mod/termux/proot-distro.md) | Termux용 PRoot 기반 Linux 배포판 관리자로, Ubuntu나 Debian 같은 배포판을 쉽게 설치하고 실행할 수 있습니다. |
| [x termux alpine](/ko/mod/termux/alpine.md) | Alpine Linux 배포판, 단축키: 'x termux alp' |
| [x termux archlinux](/ko/mod/termux/archlinux.md) | Arch Linux 배포판, 단축키: 'x termux arch' |
| [x termux debian](/ko/mod/termux/debian.md) | Debian Linux 배포판, 단축키: 'x termux deb' |
| [x termux fedora](/ko/mod/termux/fedora.md) | Fedora Linux 배포판, 단축키: 'x termux fed' |
| [x termux ubuntu](/ko/mod/termux/ubuntu.md) | Ubuntu Linux 배포판, 단축키: 'x termux ubu' |
| [x termux suse](/ko/mod/termux/suse.md) | SUSE Linux 배포판, 단축키: 'x termux suse' |
| [x termux prun](/ko/mod/termux/prun.md) | 지정된 배포판 안에서 명령을 실행합니다. `x termux pd run`과 같습니다 |
