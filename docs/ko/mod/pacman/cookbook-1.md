---
url: /ko/mod/pacman/cookbook-1.md
---

# x pacman - 인터랙티브 소프트웨어 검색·관리, 원클릭 미러 전환

## 인터랙티브 소프트웨어 검색 도구

`pacman`은 Arch Linux와 그 파생 배포판(Manjaro, EndeavourOS, ArcoLinux 등)의 패키지 매니저로, 소프트웨어 패키지의 설치, 업그레이드, 관리를 담당합니다. 바이너리 패키지와 로컬에서 컴파일하는 AUR 패키지(AUR 헬퍼 사용)를 모두 지원합니다.

소프트웨어 검색과 관리의 효율을 높이기 위해 `x pacman`은 `fzf` 기반 인터랙티브 앱을 제공합니다. 사용자는 여기에서 다양한 소프트웨어 도구와 설치 정보를 빠르게 찾고 확인할 수 있습니다.

::: tip
환경에 `fzf`가 설치되어 있지 않다면, `x pacman` 명령을 실행할 때 `x-cmd`가 자동으로 `fzf`를 내려받아 실행합니다 — `fzf`를 미리 설치할 필요가 없습니다
:::

```sh
x pacman
```

![x pacman](/ko/image/mod/pacman.1_1.webp)

![x pacman](/ko/image/mod/pacman.1_2.webp)

인터랙티브 앱에서는 모호 검색으로 소프트웨어 도구를 찾을 수 있습니다:

::::ul
:::li 왼쪽 창
소프트웨어 도구의 패키지 이름을 보여 줍니다
:::

:::li 오른쪽 창
버전, 의존성 등 소프트웨어 도구에 관한 정보를 보여 줍니다
:::

:::li 다음 단계
소프트웨어를 선택하고 Enter 키를 누르면 설치나 제거 등 다음 단계의 빠른 동작 메뉴가 나타납니다
:::
::::

이 인터랙티브 방식을 쓰면 복잡한 pacman 명령어를 외우지 않고도 시스템의 소프트웨어 패키지를 효율적으로 찾고 관리할 수 있습니다.

## pacman 미러 빠르게 전환하기

pacman은 기본적으로 시스템에 설정된 미러 소스를 사용하지만, 지역마다 미러의 속도와 안정성이 다를 수 있습니다.

다운로드를 더 빠르고 안정적으로 만들려면 다음 명령으로 미러 소스를 전환할 수 있습니다. 예를 들어 pacman 미러 소스를 청하대학교 미러(TUNA)로 설정하려면:

```sh
x pacman mirror set tuna
```

![x pacman](/ko/image/mod/pacman.1_3.webp)

위 명령을 실행하면 `x pacman`이 `/etc/pacman.d/mirrorlist` 설정 파일을 자동으로 갱신하고 **패키지 DB를 새로 고칩니다**.

그 밖에도 `x pacman`은 Alibaba Cloud, 중국과학기술대학교(USTC) 등 여러 미러 소스를 설정하는 것을 지원합니다. `x pacman mirror ls` 명령을 실행하면 사용 가능한 모든 미러 소스를 볼 수 있습니다.

::: tip
`x pacman mirror ls`로 사용 가능한 모든 미러 소스를 확인하세요
:::

---
[More] pacman 모듈에 대해 더 알고 싶다면 x-cmd 공식 웹사이트를 방문하세요 - x-cmd.com/mod/pacman
