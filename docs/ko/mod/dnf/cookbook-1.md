---
url: /ko/mod/dnf/cookbook-1.md
---

# x dnf - Fedora/CentOS 패키지 관리 경험 개선하기

Fedora 나 CentOS(그리고 그 밖의 RPM 기반 배포판) 사용자에게 `dnf` 는 꼭 필요한 일상적인 패키지 관리 도구입니다. `x dnf` 명령은 네이티브 `dnf` 위에 일련의 확장을 더해, 자주 하는 작업을 단순화하고 효율과 사용 경험을 높입니다. 특히 네트워크 환경이 좋지 않거나 미러 소스를 자주 바꿔야 하는 상황에서 큰 도움이 됩니다.

<Terminal demo="/mod/dnf.cn.json" size="large" />

## 인터랙티브 탐색: 패키지를 쉽게 찾고 설치하기

`dnf search` 후 `dnf install` 하는 흐름에 지치셨나요? `x dnf` 는 패키지 검색, 정보 보기, 설치를 한 화면에서 끝내는 강력한 인터랙티브 화면을 제공합니다.

터미널에 그대로 입력하세요:

```bash
x dnf
```

기본적으로 `x dnf` 는 `fzf` 기반의 모호 검색 화면을 띄웁니다(시스템에 `fzf` 가 설치돼 있는 경우). 키워드를 입력해 패키지 목록을 바로 걸러낼 수 있습니다.

::: tip
시스템에 `fzf` 가 설치되어 있지 않다면 `x dnf` 는 자동으로 `dmenu` 같은 대안으로 대체합니다.
:::

이 화면에서는:

::::ul
:::li **실시간 검색**: 문자를 입력해 패키지 목록을 실시간으로 걸러냅니다.
:::li **정보 미리보기**: 패키지를 선택하면 오른쪽 창에 `dnf info` 출력이 표시되어 패키지 내용을 빠르게 파악할 수 있습니다.
:::li **동작 선택**: Enter 키로 패키지를 선택하면 다음 동작을 고르는 메뉴가 뜹니다:
   - **설치**: 선택한 패키지를 설치합니다.
   - **재설치**: 선택한 패키지를 다시 설치합니다.
   - **정보**: 패키지 상세 정보를 다시 봅니다.
   - **저장소 둘러보기**: 브라우저에서 Fedora Packages 웹사이트의 패키지 페이지를 엽니다.
   - **dnf --help**: 네이티브 dnf 도움말을 봅니다.
   - **EXIT**: 나갑니다.
:::

이 인터랙티브 화면은 새 소프트웨어를 찾고 설치하는 과정을 크게 단순화해 줍니다. 정확한 패키지 이름을 모를 때 특히 유용합니다.

:::
:::
::::

## 편리한 미러 소스 관리

중국에서 Fedora/CentOS 공식 저장소에 접근할 때 가끔 느릴 수 있습니다. 국내 미러 소스로 바꾸는 것은 흔한 최적화 방법이고, `x dnf` 는 이 과정을 아주 간단하게 만들어 줍니다.

### 사용할 수 있는 미러 소스 보기

`x-cmd` 는 자주 쓰는 국내 미러 소스를 미리 준비해 두었습니다. 다음 명령으로 목록을 볼 수 있습니다:

```bash
x dnf mirror ls
```

출력은 다음과 같습니다:

```
Code       Url                                      Name
ali        https://mirrors.aliyun.com               Aliyun Mirror
huawei     https://mirrors.huaweicloud.com          Huawei Cloud Mirror
tuna       https://mirrors.tuna.tsinghua.edu.cn     Tsinghua University Mirror
ustc       https://mirrors.ustc.edu.cn              USTC Mirror
bfsu       https://mirrors.bfsu.edu.cn              Beijing Foreign Studies University Mirror
```

미러 코드, URL, 이름이 나열됩니다.

### 원클릭 미러 소스 전환

Aliyun 미러로 바꾸고 싶다면 이렇게 실행하세요:

```bash
x dnf mirror set ali
```

`x dnf` 는 다음 작업을 자동으로 처리합니다:

::::ol
:::li **백업**: 현재 `/etc/yum.repos.d/fedora.repo` 와 `/etc/yum.repos.d/fedora-updates.repo` 파일을 백업합니다(나중에 복원해야 할 경우를 위해).
:::li **설정 수정**: 저장소 설정 파일을 수정해 `metalink` 줄을 주석 처리하고, `baseurl` 을 해당 Aliyun 미러 주소로 바꾸고 활성화합니다.
:::li **권한 처리**: 현재 사용자에게 설정 파일을 직접 수정할 권한이 없다면 `x dnf` 가 안내를 띄우고 `sudo` 로 수정 작업을 수행합니다.
:::li **캐시 갱신**: `dnf clean all` 과 `dnf makecache --refresh` 를 자동으로 실행해 오래된 캐시를 비우고 새 미러 소스를 적용합니다.
:::

::: warning
미러 소스를 전환하면 시스템 저장소 설정 파일이 수정됩니다. 진행하기 전에 이 변경이 미치는 영향을 충분히 확인하세요. `x dnf` 는 원래 설정 파일을 자동으로 백업하므로 필요하면 직접 복원할 수 있습니다.
:::

마찬가지로 `ali` 대신 `tuna`, `huawei` 같은 `x dnf mirror ls` 에 나오는 다른 코드로 바꿔 해당 미러 소스로 전환할 수 있습니다.


:::
:::
:::
::::

## 요약

`x dnf` 는 네이티브 `dnf` 를 돕는 강력한 도구로, 인터랙티브 패키지 브라우저와 극단적으로 단순화된 미러 소스 관리 덕분에 Fedora/CentOS 시스템의 패키지 관리 효율과 편의를 크게 높여 줍니다. 소프트웨어를 빠르게 찾아 설치하든 다운로드 속도를 최적화하든, `x dnf` 는 상당한 시간과 수고를 아껴 드립니다. 지금 바로 `x dnf` 를 실행해 더 매끄러운 패키지 관리를 경험해 보세요!
