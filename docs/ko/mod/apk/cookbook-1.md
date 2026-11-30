---
url: /ko/mod/apk/cookbook-1.md
---

# x apk - Alpine Linux 패키지 관리자 확장

Alpine Linux 은 가볍고 안전한 설계로 사랑받습니다. 공식 패키지 관리자인 `apk` 도 마찬가지로 간결하고 효율적입니다. 하지만 가끔 더 편한 조작감, 더 쉬운 미러 전환, 더 앞선 보안 보호가 필요할 때가 있습니다. `x apk` 은 바로 그럴 때를 위해 만들어졌으며, 네이티브 `apk` 위에 새로운 사용 경험을 얹어 드립니다.

<Terminal demo="/cookbook/mod/apk.1.cn.json" size="large" />

## 인터랙티브 탐색: 앱스토어처럼 패키지 찾아보기

정확한 패키지 이름을 외우던 시절은 이제 그만두세요. `x apk` 을 실행하면 인터랙티브 패키지 탐색 화면(기본적으로 강력한 `fzf` 도구 사용)이 열립니다. 여기서 할 수 있는 일은 다음과 같습니다.

*   **모호 검색:** 키워드를 입력하면 패키지 목록이 실시간으로 동적으로 걸러집니다.
*   **실시간 미리보기:** 패키지를 선택하면 오른쪽 패널에 상세 정보가 즉시 나타납니다.
*   **편리한 동작:** 패키지를 고른 뒤 곧바로 설치하거나 더 자세한 정보를 볼 수 있습니다.

> `fzf` 가 설치되어 있지 않아도 `x apk` 을 실행할 때 `x-cmd` 가 자동으로 `fzf` 를 내려받아 실행하므로, 미리 설치해 둘 필요가 없습니다.

```sh
x apk
```

![x apk](/ko/image/mod/apk.1_1.webp)

이런 인터랙티브 방식은 패키지를 찾고 설치하는 문턱을 크게 낮춰 줍니다. 정확한 패키지 이름을 모르겠을 때 특히 유용합니다.

## 원클릭 미러 전환: 느린 다운로드와 작별

국내 네트워크 환경에서는 Alpine 공식 소스에 직접 연결하면 느릴 때가 있습니다. `x apk` 은 미러 관리 기능까지 넣어 더 빠른 국내 미러로 쉽게 전환할 수 있게 했습니다.

어떤 미러가 추천되는지 궁금하다면:

```sh
x apk mirror ls
```

이 명령을 실행하면 아래와 비슷한 목록이 나옵니다. 공식 소스뿐 아니라 Alibaba Cloud, Huawei Cloud, Tsinghua University 같은 자주 쓰는 국내 미러가 함께 들어 있습니다.

```
Code          Url                                  Name
official      dl-cdn.alpinelinux.org               Official
ali           mirrors.aliyun.com                   Alibaba Cloud
huawei        mirrors.huaweicloud.com              Huawei Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
ustc          mirrors.ustc.edu.cn                  USTC
sjtu          mirrors.sjtug.sjtu.edu.cn            SJTU
```

원하는 미러(예: Tsinghua 의 `tuna`)를 찾았다면, 명령 하나로 전환이 끝납니다.

```sh
x apk mirror set tuna
```

`x apk` 은 원래 설정을 자동으로 백업하고 `/etc/apk/repositories` 파일을 고쳐 쓴 다음 `apk update` 로 인덱스를 갱신합니다. 이제부터는 엄청 빠른 다운로드 속도를 누리세요! 공식 소스로 되돌리려면 `x apk mirror unset` 을 사용하면 됩니다.

## 보안 스캔: 선제적 방어로 문제를 미리 막기

소프트웨어 공급망 보안은 점점 중요해지고 있습니다. 시스템에 설치된 패키지에 알려진 취약점이 있나요? `x apk` 은 `osv-scanner` 를 내장해 설치된 패키지와 그 의존 관계를 편하게 스캔해 보안 문제를 찾을 수 있게 합니다.

```sh
x apk osv
```

이 명령은 `/lib/apk/db/installed` 파일을 분석해 설치된 패키지 목록을 OSV-Scanner 에 넘겨 검사합니다. 스캔이 끝나면 발견된 잠재적 취약점을 보고해 주므로, 위험을 가늠하고 적시에 대응(패키지 업그레이드 등)할 수 있습니다. 시스템 보안 유지에 꼭 필요한 단계입니다.

::: tip
`x apk` 은 인터랙티브 화면, 편리한 미러 관리, 내장 보안 스캔으로 네이티브 `apk` 사용 경험을 크게 개선합니다. Alpine 초보자든 오래된 사용자든 `x apk` 이 있으면 패키지 관리를 더 효율적이고 안전하게 할 수 있습니다. 한번 해 보세요!
:::
