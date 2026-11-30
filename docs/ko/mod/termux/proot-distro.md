---
url: /ko/mod/termux/proot-distro.md
---
# x termux proot-distro

Termux용 PRoot 기반 Linux 배포판 관리자로, Ubuntu나 Debian 같은 배포판을 쉽게 설치하고 실행할 수 있습니다.

## 예시

지원되는 배포판 목록 보기

```sh
x termux pd ls
```

Ubuntu 배포판 설치

```sh
x termux pd install ubuntu
```

Ubuntu 배포판 실행

```sh
x termux pd run ubuntu
```

Ubuntu 배포판에 로그인

```sh
x termux pd login ubuntu
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | 원본 termux-proot-distro를 수정한 버전인 새로운 proot-distro 코드베이스를 만들 것입니다.

재개 가능한 다운로드를 보장하기 위해 curl 대신 aria2를 사용합니다 (동시성 제한은 2). 중국 본토 사용자를 위해 일부 GitHub 주소는 자동으로 Codeberg 주소로 변환됩니다.

따라서 사용자가 mirror 명령으로 미러 소스를 수동으로 설정할 필요가 없습니다.

proot-distro는 안전성을 위해 이미지의 해시섬을 확인하므로 다운로드가 그에 맞게 리디렉션됩니다.

이 명령은 아직 실험 단계입니다. |
| [x termux proot-distro install](#x-termux-proot-distro-install) | 지정한 배포판을 설치합니다. |
| [x termux proot-distro run](#x-termux-proot-distro-run) | 지정한 배포판에서 명령을 실행합니다. `x termux pg login`과 비슷하지만 배포판을 자동으로 다운로드하고 설치합니다.

나중에 docker run과 같은 기능이 더 추가될 예정입니다.

login과 마찬가지로 proot 컨테이너를 만드는 데 시간이 걸리며, Android 기기에 Termux 앱의 전력 최적화가 설정되어 있으면 생성 시간이 변동할 수 있습니다(제 기기에서는 2초에서 10초까지 변하지만, 전력 최적화를 끄면 2초로 안정됩니다). |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | proot-distro 실행 환경을 준비합니다. 일반적으로 수동으로 호출할 필요가 없습니다.

구현은 pkg를 통해 proot와 proot-distro를 설치하는 방식이며, run 하위 명령이 필요에 따라 자동으로 호출합니다. |
| [x termux proot-distro help](#x-termux-proot-distro-help) | 이 도움말 정보를 표시합니다 |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | 지정한 배포판을 백업합니다 |
| [x termux proot-distro list](#x-termux-proot-distro-list) | 지원되는 배포판과 설치 상태를 나열합니다 |
| [x termux proot-distro login](#x-termux-proot-distro-login) | 지정한 배포판의 로그인 셸을 시작합니다 |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | 지정한 배포판을 삭제합니다. 경고: 이 명령은 데이터를 파괴합니다! |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | 설치된 배포판의 이름을 변경합니다 |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | 지정한 배포판을 처음부터 다시 설치합니다. 경고: 이 명령은 데이터를 파괴합니다! |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | 지정한 배포판을 복원합니다. 경고: 이 명령은 데이터를 파괴합니다! |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | 다운로드된 파일의 캐시를 지웁니다 |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | 배포판에서 파일을 가져오거나 배포판으로 복사합니다 |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | 배포판의 루트 디렉터리를 저장하는 디렉터리를 출력합니다. |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | 지정한 배포판의 루트 디렉터리로 이동합니다. |


### x termux proot-distro cnpatch

원본 termux-proot-distro를 수정한 버전인 새로운 proot-distro 코드베이스를 만들 것입니다.

재개 가능한 다운로드를 보장하기 위해 curl 대신 aria2를 사용합니다 (동시성 제한은 2). 중국 본토 사용자를 위해 일부 GitHub 주소는 자동으로 Codeberg 주소로 변환됩니다.

따라서 사용자가 mirror 명령으로 미러 소스를 수동으로 설정할 필요가 없습니다.

proot-distro는 안전성을 위해 이미지의 해시섬을 확인하므로 다운로드가 그에 맞게 리디렉션됩니다.

이 명령은 아직 실험 단계입니다.


- **사용법**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

지정한 배포판을 설치합니다.


- **사용법**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

지정한 배포판에서 명령을 실행합니다. `x termux pg login`과 비슷하지만 배포판을 자동으로 다운로드하고 설치합니다.

나중에 docker run과 같은 기능이 더 추가될 예정입니다.

login과 마찬가지로 proot 컨테이너를 만드는 데 시간이 걸리며, Android 기기에 Termux 앱의 전력 최적화가 설정되어 있으면 생성 시간이 변동할 수 있습니다(제 기기에서는 2초에서 10초까지 변하지만, 전력 최적화를 끄면 2초로 안정됩니다).


- **예시**:

Debian 배포판에서 ls /bin 실행

```sh
x termux pd run debian ls /bin
```

Alpine 배포판에서 sh 실행

```sh
x termux pd run alpine sh
```

- **사용법**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

proot-distro 실행 환경을 준비합니다. 일반적으로 수동으로 호출할 필요가 없습니다.

구현은 pkg를 통해 proot와 proot-distro를 설치하는 방식이며, run 하위 명령이 필요에 따라 자동으로 호출합니다.


- **사용법**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

이 도움말 정보를 표시합니다


- **사용법**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

지정한 배포판을 백업합니다


- **사용법**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

지원되는 배포판과 설치 상태를 나열합니다


- **사용법**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

지정한 배포판의 로그인 셸을 시작합니다


- **사용법**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

지정한 배포판을 삭제합니다. 경고: 이 명령은 데이터를 파괴합니다!


- **사용법**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

설치된 배포판의 이름을 변경합니다


- **사용법**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

지정한 배포판을 처음부터 다시 설치합니다. 경고: 이 명령은 데이터를 파괴합니다!


- **사용법**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

지정한 배포판을 복원합니다. 경고: 이 명령은 데이터를 파괴합니다!


- **사용법**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

다운로드된 파일의 캐시를 지웁니다


- **사용법**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

배포판에서 파일을 가져오거나 배포판으로 복사합니다


- **사용법**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

배포판의 루트 디렉터리를 저장하는 디렉터리를 출력합니다.


- **사용법**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

지정한 배포판의 루트 디렉터리로 이동합니다.


- **사용법**:

```sh
x termux proot-distro|pd cd
```