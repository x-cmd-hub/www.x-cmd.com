---
url: /ko/mod/termux/cookbook-2.md
---

# Termux 로 휴대용 Linux 개발 환경 만들기
## Termux + PRoot: 모바일 기기에서 Linux 서브시스템 실행하기
Termux 와 `proot-distro` 도구를 활용하면 Android 시스템에서 여러 주류 Linux 배포판(Ubuntu, Debian, Alpine 등)을 실행할 수 있습니다. root 권한 없이도 비교적 완전한 Linux 환경을 제공합니다. `chroot` 를 에뮬레이션하는 PRoot 기술 덕분에, 이 배포판들은 사용자 공간에서 동작해 일정 수준의 격리와 이식성을 제공합니다.

조작의 복잡도를 낮추기 위해 `x-cmd` 는 설치, 시작, 관리 과정을 캡슐화했습니다. 덕분에 더 간단한 명령어로 Linux 서브시스템을 빠르게 배포할 수 있습니다.

---
## proot-distro 란?

`proot-distro` 는 Termux 에 권장되는 Linux 서브시스템 관리 도구입니다. 주로 **PRoot** 기술로 사용자 모드 Linux 컨테이너 환경을 만들어, root 권한이 없는 기기에도 잘 맞습니다.

### 특징:
- **여러 배포판 지원**: Ubuntu, Debian, Fedora, Alpine 등.
- **파일 시스템 격리**: 각 배포판은 자신만의 독립적인 루트 디렉터리를 갖습니다.
- **사용자 공간 동작**: Android 시스템 자체에 영향을 주지 않으며 시스템 파티션을 바꿀 필요가 없습니다.
- **관리 편의성**: 모든 배포판 데이터가 Termux 사용자 디렉터리 안에 있어 자유롭게 옮기거나 정리할 수 있습니다.

### x-cmd 가 만들어 주는 proot-distro 사용 경험
`x-cmd` 는 `m pd`(배포판 관리), `m prun`(배포판 실행) 같은 캡슐화된 명령어를 제공해, 사용자가 Linux 서브시스템과 더 직관적으로 다룰 수 있게 해 줍니다.

- 배포판 원클릭 설치 또는 제거.
- 국내 미러 소스 자동 설정 (가능한 경우).
- 단순화된 명령어 구조와 통일된 명령어 경험.

> Termux 에서 `x-cmd` 는 `x termux` 의 별칭으로 `m` 명령어를 기본 제공해 빠른 호출을 돕습니다. 이후의 명령어 예제는 모두 `m` 을 접두사로 쓰겠습니다.

**예제: Ubuntu 설치 및 실행**
```bash
curl https://get.x-cmd.com | sh
m ubu  # Ubuntu 서브시스템을 설치하고 시작합니다
```
**다른 Linux 환경 시작하기**
```bash
m alp   # Alpine 시작
m fed   # Fedora 시작
```

## 핵심 명령어 설명: `m pd` 시리즈

`m pd` 는 `x termux pd` 의 약자로, proot-distro 의 관리 진입점 역할을 합니다. 배포판 조회, 설치, 제거 같은 기능을 지원합니다:
1. 지원되는 Linux 배포판 목록 보기.
```bash
m pd ls
```
2. Debian 서브시스템 설치.
```bash
m pd install debian
```
3. Ubuntu 서브시스템 제거 (다운로드한 rootfs 와 환경 설정 정리).
```bash
m pd remove ubuntu
```
> 이걸 "패키지 관리자" 라고 생각해도 됩니다. 다만 개별 패키지가 아니라 배포판 전체를 관리한다는 점이 다릅니다.

---
## 중국 지역 proot-distro 미러 가속

일부 proot-distro 미러가 GitHub 같은 해외 플랫폼에 올라 있어, 중국 지역에서는 접근 속도가 느릴 수 있습니다. 이를 해결하기 위해 x-cmd 는 다음과 같이 했습니다:
```bash
# Use the `cnpatch` subcommand to accelerate download speeds in the China region
m pd cnpatch
```
1. **미러 호스팅**: x-cmd 는 Codeberg 에 `proot-distro` 의 미러를 호스팅합니다.
2. **다운로드 최적화**: proot-distro 는 소스 변경 기능을 기본 제공하지 않으므로, x-cmd 는 실행할 때 proot-distro 스크립트를 복사해 수정합니다. 덕분에 **Codeberg** 에서 내려받으면서 동시에 `aria2` 를 써서 끊김 없는 다운로드와 다운로드 품질을 유지합니다.

---

## 파일 접근: 데이터를 어떻게 공유하나요?
`proot-distro` 는 기본적으로 다음 디렉터리를 자동으로 마운트합니다:
* `~/storage`: Termux 가 권한을 부여받은 Android 외부 저장소 (예: Downloads, Pictures, DCIM 등)
* `~`: Termux 홈 디렉터리

이렇게 하면 배포판 안에서 곧바로 휴대폰 파일을 다룰 수 있습니다. 예를 들어:
```bash
cd /data/data/com.termux/files/home/storage/downloads
ls
```
이제 Ubuntu 안에서 휴대폰으로 내려받은 파일을 편집하거나, `python` 으로 사진을 처리하고, `ffmpeg` 로 영상을 트랜스코딩하고, `awk` 로 로그 데이터를 처리할 수 있습니다.

## 요약: Termux 기능을 확장하는 실용적인 도구 체인
Termux 와 x-cmd 가 제공하는 캡슐화된 명령어를 결합하면, 사용자는 Android 기기에서 여러 Linux 서브시스템을 빠르게 배포하고 실행할 수 있습니다. 이 구성은 모바일 개발, 원격 운영, 학습, 테스트 시나리오에 적합합니다. 전체 과정이 root 권한에 의존하지 않고 설정 흐름도 단순해, 동작하는 터미널 환경이 필요한 사용자에게 알맞습니다.
