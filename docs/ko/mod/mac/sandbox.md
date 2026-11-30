---
url: /ko/mod/mac/sandbox.md
---
# x mac sandbox

Sandbox는 macOS의 sandbox-exec을 감싸는 래퍼이며, 이제 `-0|-1|-3|-5|-9`로 기본 권한을 설정하고 권한을 추가하거나 제거할 수 있습니다.

## 예시

claudecode를 열고 다음 경로 접근을 거부: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

규칙 집합 9는 기본적으로 모든 권한을 허용합니다. curl의 인터넷 접근을 막으려면 --no-net을 지정해야 합니다

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

규칙 집합 0은 기본적으로 모든 권한을 거부합니다. /bin/echo 같은 명령을 실행하려면 --init 및 파일 /bin/echo의 실행 권한을 지정해야 합니다

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

규칙 집합 1은 시스템 bin 폴더 접근 및 echo 같은 기본 명령 실행을 위한 기본 권한을 제공합니다

```sh
x mac sb -1 /bin/echo hi
```

규칙 집합 3은 ls 같은 비대화형 명령줄 도구 실행을 위한 기본 권한을 제공합니다

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

규칙 집합 3은 ls 같은 비대화형 명령줄 도구 실행에 기본 권한을 제공하지만, 대상 디렉터리에 대한 권한은 사용자가 계속 부여해야 합니다

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

규칙 집합 5는 bash 같은 대화형 CLI 애플리케이션 실행을 위한 기본 권한을 제공합니다

```sh
x mac sb -5 bash
```

규칙 집합 5는 `x-cmd ls` 같은 터미널 애플리케이션 실행을 위한 기본 권한을 제공합니다

```sh
x mac sb -5 x-cmd ls
```

/tmp에 대한 쓰기 접근을 거부합니다. `touch /tmp/test.txt` 명령은 실패해야 합니다.

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

특정 파일 `/etc/hosts`에 대한 읽기 접근을 허용합니다. `cat /etc/hosts` 명령은 성공해야 합니다.

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

`/tmp`에 대한 모든 파일 시스템 접근을 거부합니다. `ls /tmp` 명령은 실패해야 합니다.

```sh
x mac sb -0 -d /tmp ls /tmp
```

## 사용법

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | 지정한 작업 디렉터리 접근 허용 |
| `--wf`, `--workfile` |  | 지정한 작업 파일 접근 허용 |
| `--trace` |  | 디버그 정보를 지정한 파일에 기록 |
| `-c`, `--code` |  | 사용자 지정 샌드박스 규칙 코드 추가 |
| `-q` |  | 샌드박스 규칙 코드 빠르게 추가(단축형) |
| `-a` |  | 파일 또는 경로에 대한 작업을 허용합니다. 형식: `[rwx]:경로`. `r` 읽기, `w` 쓰기, `x` 실행. `p` 파일 또는 하위 디렉터리(기본). 예: `r:/path/to/file`(파일 읽기), `w:/path/to/dir`(디렉터리 쓰기), `x:/bin/bash`(실행), `d:/tmp`(디렉터리 및 하위 디렉터리), `f:/etc/hosts`(특정 파일) |
| `-d` |  | 파일 또는 경로에 대한 작업을 거부합니다. 형식은 -a와 동일 |
| `-F` |  | 지정한 경로에 대한 파일 시스템 접근 거부 (x-denyfs) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--dryrun` | 생성된 샌드박스 프로파일만 표시하고 명령을 실행하지 않음 |
| `--pp`, `--print-policy` | 생성된 샌드박스 정책 표시 |
| `-9` | 기본적으로 모든 작업을 허용 (allow default). 사용자는 실수로 인한 오류를 방지하거나 개인정보 유출을 막기 위해 권한을 줄일 수 있으며, 이로써 블랙리스트 방식의 보안 샌드박스를 구축할 수 있습니다 |
| `-1` | 규칙 집합 1(x-ruleset-1) 사용, 시스템 bin 폴더 접근 및 기본 명령 실행 권한 제공 |
| `-3` | 규칙 집합 3(x-ruleset-3) 사용, 비대화형 명령줄 도구 실행 권한 제공 |
| `-5` | 규칙 집합 5(x-ruleset-5) 사용, 대화형 CLI 애플리케이션 실행 권한 제공 |
| `-8` | 규칙 집합 8(x-ruleset-8) 사용, 클립보드 접근 권한 제공 |
| `--init` | 초기화 작업 허용 (x-init) |
| `--all` | 모든 파일 시스템 접근 허용 (x-allow-rwx "/") |
| `--allrx` | 읽기 및 실행 권한 허용 (x-allow-allrx) |
| `--tty` | TTY 접근 허용 (x-allow-tty) |
| `--no-tty` | TTY 접근 거부 (x-deny-tty) |
| `--homebin` | 사용자의 홈 bin 디렉터리 접근 허용 |
| `--sysbin` | 시스템 bin 디렉터리 접근 허용 |
| `--home` | 사용자의 홈 디렉터리 접근 허용 |
| `--no-home` | 사용자의 홈 디렉터리 접근 거부 |
| `--pwd` | 현재 작업 디렉터리 접근 허용 |
| `--no-pwd` | 현재 작업 디렉터리 접근 거부 |
| `--ws` | 워크스페이스 디렉터리 접근 허용(.x-cmd가 있는 가장 최근 디렉터리) |
| `--no-ws` | 워크스페이스 디렉터리 접근 거부(.x-cmd가 있는 가장 최근 디렉터리) |
| `--fork` | 프로세스 포크 허용 (x-allow-fork) |
| `--no-fork` | 프로세스 포크 거부 (x-deny-fork) |
| `--net` | 네트워크 접근 허용 (x-allow-net) |
| `--no-net` | 네트워크 접근 거부 (x-deny-net) |
| `--e` | 파일 존재 확인 허용 (x-allow-file-existence-check) |
| `--no-e` | 파일 존재 확인 거부 (x-deny-file-existence-check) |
| `--ioctl` | ioctl 작업 허용 (x-allow-ioctl) |
| `--no-ioctl` | ioctl 작업 거부 (x-deny-ioctl) |
| `--pb` | 클립보드 접근 허용 (x-allow-pb) |
| `--no-pb` | 클립보드 접근 거부 (x-deny-pb) |
| `--root` | 루트 파일 시스템 접근 허용 (x-allow-rwx "/") |
| `--no-root` | 루트 파일 시스템 접근 거부 (x-denyfs "/") |
