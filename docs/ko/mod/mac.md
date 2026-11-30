---
url: /ko/mod/mac.md
---
# x mac

Mac 모듈은 macOS 사용자를 위해 설계된 편리한 도구 모음입니다. 스크립트를 사용한 작업 자동화나 Mac 원격 관리를 쉽게 하는 것이 목표입니다.

## 예시

sudo 인증에 지문(touchid)을 사용하고 실패하면 비밀번호 인증으로 되돌아가기

```sh
x mac tidsudo enable
```

claudecode를 열되 $HOME/.bitcoin, $HOME/.ssh, $HOME/Library 접근을 거부

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

별칭 기능을 활성화합니다. 매개변수를 제공하지 않으면 기본값은 m이며, 이후 m을 x mac 대신 사용할 수 있습니다

```sh
x mac alias enable
```

시스템 정보 표시

```sh
x mac info
```

배터리 정보 가져오기

```sh
x mac b
```

출력 볼륨을 24%로 조정

```sh
x mac vol set 24
```

네트워크 품질 테스트

```sh
x mac net test
```

데스크톱 화면 잠금

```sh
x mac lock
```

절전 모드로 전환

```sh
x mac sleep
```

경고를 무시하고 컴퓨터를 강제로 종료했습니다

```sh
x mac shutdown -y
```

휴지통 비우기

```sh
x mac trash empty
```

디스크 목록 표시

```sh
x mac disk ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac info](/ko/mod/mac/info.md) | 시스템 정보 표시 |
| [x mac mem](/ko/mod/mac/mem.md) | 시스템 메모리 사용량 표시 (vm_stat 기준) |
| [x mac battery](/ko/mod/mac/battery.md) | 배터리 정보 가져오기 |
| [x mac alias](/ko/mod/mac/alias.md) | `x mac` 명령의 별칭 설정 |
| [x mac note](/ko/mod/mac/note.md) | Apple Notes를 위한 명령줄 인터페이스 |
| [x mac re](/ko/mod/mac/re.md) | Apple Reminders를 관리하는 CLI |
| [x mac lock](/ko/mod/mac/lock.md) | 데스크톱 잠금 화면 |
| [x mac screensave](/ko/mod/mac/screensave.md) | 스크린세이버 활성화 |
| [x mac sleep](/ko/mod/mac/sleep.md) | 절전 모드로 전환 중 |
| [x mac restart](/ko/mod/mac/restart.md) | 시스템 재시작 |
| [x mac logout](/ko/mod/mac/logout.md) | 현재 사용자 로그아웃 |
| [x mac shutdown](/ko/mod/mac/shutdown.md) | 시스템 종료 |
| [x mac sysctl](/ko/mod/mac/sysctl.md) | sysctl 데이터에 대한 빠른 대화형 접근 |
| [x mac vol](/ko/mod/mac/vol.md) | 출력 볼륨 관리 |
| [x mac disk](/ko/mod/mac/disk.md) | 디스크 관리 |
| [x mac bluetooth](/ko/mod/mac/bluetooth.md) | Bluetooth 관리 |
| [x mac proxy](/ko/mod/mac/proxy.md) | Wi-Fi 네트워크 프록시 설정 관리. 'x mac wifi proxy' 단축키. |
| [x mac wifi](/ko/mod/mac/wifi.md) | Wi-Fi 관리 |
| [x mac net](/ko/mod/mac/net.md) | 네트워크 관리 |
| [x mac sshd](/ko/mod/mac/sshd.md) | OpenSSH 서버 관리 |
| [x mac fw](/ko/mod/mac/fw.md) | 방화벽 관리 |
| [x mac ntp](/ko/mod/mac/ntp.md) | 네트워크 시간 프로토콜(NTP) 설정 관리 |
| [x mac airdrop](/ko/mod/mac/airdrop.md) | AirDrop 관리 |
| [x mac vpn](/ko/mod/mac/vpn.md) | VPN 연결 관리 |
| [x mac dock](/ko/mod/mac/dock.md) | Dock 관리 |
| [x mac wallpaper](/ko/mod/mac/wallpaper.md) | 데스크톱 배경화면 관리 |
| [x mac launchpad](/ko/mod/mac/launchpad.md) | Launchpad 인터페이스 관리 |
| [x mac appid](/ko/mod/mac/appid.md) | /Applications 디렉터리에 설치된 모든 애플리케이션과 App ID를 나열합니다 |
| [x mac trash](/ko/mod/mac/trash.md) | 휴지통 관리 |
| [x mac as](/ko/mod/mac/as.md) | Mac App Store 관리 |
| [x mac tidsudo](/ko/mod/mac/tidsudo.md) | sudo 인증을 위한 TouchID 지원 관리 |
| [x mac systemsetup](/ko/mod/mac/systemsetup.md) | 시스템 설정 |
| [x mac name](/ko/mod/mac/name.md) | 기기 이름 관리 |
| [x mac lang](/ko/mod/mac/lang.md) | 시스템 언어 설정 관리 |
| [x mac sandbox](/ko/mod/mac/sandbox.md) | Sandbox는 macOS의 sandbox-exec을 감싸는 래퍼이며, 이제 `-0|-1|-3|-5|-9`로 기본 권한을 설정하고 권한을 추가하거나 제거할 수 있습니다. |
