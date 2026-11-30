---
url: /ko/mod/apt/cookbook-1.md
---

# x apt - 더 똑똑한 Debian/Ubuntu 패키지 관리

Debian, Ubuntu 또는 그 파생 배포판(Kali, Raspberry Pi OS 등)에서 자주 일하는 분이라면 `apt` 명령어에 익숙하실 겁니다. 그런데 패키지를 검색하거나, 국내 미러로 바꾸거나, 보안 취약점을 확인할 때 네이티브 `apt` 가 좀 불편하다고 느껴진 적은 없으신가요? `x apt` 은 바로 그 불편함을 없애기 위해 만들어졌습니다. `apt` 의 모든 기능을 그대로 쓰면서도, 패키지 관리 작업을 더 효율적이고 쾌활하게 만들어 주는 확장이 잔뜩 들어 있습니다.

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## 주요 기능

::::ul
:::li 인터랙티브 탐색
`apt search` 로 넘쳐나는 정보에서 벗어나세요. `fzf` 나 `pick` 을 기반으로 한 화면으로 패키지를 편하게 찾고, 미리 보고, 선택할 수 있습니다.
:::

:::li 원클릭 미러 전환
국내 미러(Alibaba, Tsinghua, USTC 등)를 기본 지원합니다. `x apt mirror` 로 `sources.list` 를 직접 고치지 않아도 가볍게 전환할 수 있습니다.
:::

:::li 보안 스캔
`osv-scanner` 를 내장했습니다. `x apt osv` 한 줄이면 설치된 패키지의 알려진 취약점을 스캔해 시스템 보안을 지킬 수 있습니다.
:::

:::li 스마트 프록시
`x apt proxy` 로 `apt` 작업에 쓸 네트워크 프록시를 설정하고 관리하기가 한결 쉬워집니다.
:::

:::li 매끄러운 sudo
root 권한이 필요한 작업(설치, 업데이트, 미러 전환)을 수행할 때 `x apt` 이 알아서 `sudo` 를 사용합니다. 직접 붙일 필요가 없습니다.
:::
::::

## 인터랙티브 탐색: 앱스토어처럼 소프트웨어 찾아보기

`apt search` 결과를 계속 스크롤하다 지치셨나요? `x apt` (또는 `x apt fz`) 을 실행해 보세요!

```sh
x apt
```

이렇게 실행하면 `fzf` 기반의 인터랙티브 화면이 열립니다(환경이 지원할 때). 여기서 할 수 있는 일은 다음과 같습니다.

1.  **실시간 검색:** 키워드를 입력하면 패키지가 동적으로 걸러집니다.
2.  **상세 미리보기:** 패키지를 선택하면 오른쪽 패널에 `apt show` 정보가 나옵니다. 설명, 버전, 의존 관계를 구문 강조로 보여 주니 편하게 읽을 수 있습니다.
3.  **빠른 동작:** 패키지를 선택하면 다음 단계 선택 메뉴가 뜹니다. 설치, 재설치, 상세 보기, 심지어 패키지 공식 저장소 페이지까지 둘러볼 수 있습니다!

![x apt](/ko/image/mod/apt.1_1.webp)

이런 인터랙티브 방식은 어떤 소프트웨어를 설치할지 찾고 결정하는 과정을 크게 효율적으로 만들어 줍니다.

## 수동 미러 전환에서 벗어나기: 쉬운 국내 미러 전환

국내 네트워크 환경에서는 공식 `apt` 소스가 만족스럽지 않을 수 있습니다. `x apt mirror` 로 미러 소스를 바꾸는 것이 그 어느 때보다 쉬워졌습니다.

먼저 어떤 미러가 지원되는지 확인해 보세요.

```sh
x apt mirror ls
```

아래와 비슷한 목록이 나오는데, 자주 쓰는 국내 미러 사이트와 그 별칭이 담겨 있습니다.

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   Alibaba Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
bfsu          mirrors.bfsu.edu.cn                  BFSU
ustc          mirrors.ustc.edu.cn                  USTC
tencent       mirrors.tencent.com                  Tencent Cloud
```

Tsinghua 미러로 바꾸고 싶다면 다음을 실행하면 됩니다.

```sh
x apt mirror set tuna
```

`x apt` 은 현재 소스 설정을 자동으로 백업한 다음, 시스템(Ubuntu/Debian/Kali/Raspberry Pi)과 아키텍처에 맞춰 `/etc/apt/sources.list` 나 관련 파일을 고쳐 공식 소스를 Tsinghua 로 바꿉니다(보안 업데이트 소스는 보통 공식 그대로 두거나 특정 미러를 씁니다). 마지막으로 `apt update` 를 자동으로 실행해 패키지 목록을 갱신합니다. 전체 과정에 파일을 직접 편집할 필요가 없고, 한 번의 명령으로 끝납니다! 이전 설정으로 되돌리려면 `x apt mirror unset` 을 쓰면 됩니다.

## 시스템 보안 스캔: 문제를 미리 막기

시스템에 설치된 패키지에 알려진 취약점이 있나요? `x apt osv` 로 확인해 보세요.

```sh
x apt osv
```

이 명령은 강력한 `osv-scanner` 도구를 불러와 `dpkg` 로 설치된 모든 패키지(즉 `apt` 가 관리하는 패키지)를 스캔하고, OSV(Open Source Vulnerability) 데이터베이스와 대조해 발견된 보안 취약점을 나열합니다. 서버나 개발 환경의 보안을 지키는 데 꼭 필요한 단계입니다.

::: tip
`x apt` 은 이런 세심하게 설계된 기능들로 네이티브 `apt` 사용 경험을 크게 개선합니다. `apt` 의 모든 기능(`x apt update`, `x apt upgrade`, `x apt remove <package>` 등)은 그대로 쓰면서, 인터랙티브 화면, 편리한 미러·프록시 관리, 보안 스캔으로 Debian/Ubuntu 패키지 관리를 더 능숙하게 만들어 줍니다.
:::

지금 바로 `x apt` 를 실행해 더 똑똑하고 효율적인 명령줄 패키지 관리를 경험해 보세요!
