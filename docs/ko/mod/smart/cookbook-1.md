---
url: /ko/mod/smart/cookbook-1.md
---

# x smart - 터미널에서 보는 디스크 상태 도우미

디스크 상태는 데이터 보안과 시스템 안정적 운영의 핵심입니다. `smartctl` 은 HDD(하드 디스크 드라이브)와 SSD(솔리드 스테이트 드라이브)의 SMART(Self-Monitoring, Analysis, and Reporting Technology) 데이터를 모니터링하고 보고하는 강력한 명령줄 도구입니다. 다만 `smartctl` 을 직접 쓰려면 수동 설치, 복잡한 명령어 파라미터 기억, 디바이스 경로 지정이 필요해 Linux/Unix 시스템에 익숙하지 않은 사용자에게는 진입 장벽이 됩니다.

`x smart` 은 이런 불편을 해결하기 위해 만들어졌습니다. 모든 사용자를 위한 터미널 디스크 상태 도구로, 명령줄에서 편하고 직관적인 디스크 상태 확인 경험을 제공합니다. `x smart` 을 쓰면 `smartctl` 을 설치하거나 디바이스 경로를 기억하지 않아도 디스크 SMART 정보를 빠르게 볼 수 있습니다.

::: warning
smartctl 명령어는 디스크 SMART 데이터에 접근하려면 root 권한으로 실행해야 합니다. Linux 사용자라면 x smart 이 sudo 모듈을 자동으로 호출해 명령어를 실행하므로 sudo 접두사를 직접 붙일 필요가 없습니다
:::

## 빠른 시작: 인터랙티브 디스크 목록

`x smart` 의 가장 흔하고 직관적인 사용법은 명령어를 그대로 실행하는 것입니다. 로컬 디스크 장치를 인터랙티브 모드로 나열해 주고, 확인할 디스크를 쉽게 고를 수 있습니다.

```sh
# x smart --app 과 동일
x smart
```

![smart_app](/ko/image/mod/smart.1.webp)

이 명령어는 사용할 수 있는 모든 디스크 장치를 나열하고 확인할 디스크를 고르라고 안내합니다. 선택하면 해당 디스크의 상세 SMART 정보가 표시됩니다.

## 지정한 디스크의 SMART 정보 보기

특정 디스크의 상세 정보를 알고 싶다면 `x smart` 뒤에 `-a` 파라미터와 디바이스 경로를 붙이면 됩니다:

```sh
x smart -a /dev/sda  # Linux
x smart -a c:        # Windows
```

![smart_a](/ko/image/mod/smart.2.webp)

이 명령어는 지정한 디스크의 상세 SMART 정보를 출력합니다. 인터랙티브 모드에서 디스크를 골랐을 때의 출력과 같습니다. 스크립트 자동화나 특정 디스크를 빠르게 확인할 때 특히 유용합니다. 흔한 디바이스 경로는 Linux 의 `/dev/sda`, `/dev/nvme0n1`, macOS 의 `/dev/disk0` 입니다.

## AI 와 결합해 디스크 상태를 똑똑하게 분석하기

`x smart` 의 진짜 가치는 단순한 원시 데이터 조회만이 아니라, `x-cmd` 의 AI 모듈(예: `@gemini`)과 매끄럽게 연동해 디스크 상태 데이터를 지능적으로 분석하고 보고하는 데 있습니다.

### 디스크 상태 리포트 생성

`x smart` 의 출력을 `|` 로 바로 "@gemini" 모듈에 넘기면 AI 가 전문적인 디스크 상태 리포트를 만들어 줍니다.

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

![smart_gemini_report](/ko/image/mod/smart.3.webp)

이 명령어는 `/dev/disk0` 의 SMART 데이터를 입력으로 받아 `@gemini` 이 그 데이터를 바탕으로 디스크 상태를 분석하고, 잠재적인 문제와 권장 사항을 정리한 이해하기 쉬운 리포트를 만들어 냅니다.

### 디스크 상태에 대한 인터랙티브 논의

특정 지표 하나를 더 깊이 살펴보고 싶거나 리포트에 대해 궁금한 점이 있다면 AI 와 직접 대화하면 됩니다.

```sh
x smart -a /dev/disk0 | @gemini
```

이 명령어를 실행하면 `@gemini` 이 디스크 SMART 데이터를 미리 넣어 둔 상태로 대화 세션을 시작합니다. "이 디스크의 상태는 어떤가요?", "`Reallocated_Sector_Ct` 속성은 무엇을 의미하나요?", "`Current_Pending_Sector` 를 걱정해야 하나요?" 처럼 AI 에게 직접 질문할 수 있고, AI 는 데이터를 근거로 전문적인 답변을 줍니다.

## smartmontools.com 공식 문서 검색

SMART 데이터를 보다가 낯선 속성이나 에러 코드를 만나거나, `smartctl` 에 대해 더 알고 싶다면 `x smart` 이 편리한 공식 문서 검색 기능을 제공합니다.

```sh
x smart : disk health
```

이 명령어는 `smartmontools.com` 웹사이트에서 "disk health" 내용을 DuckDuckGo 로 검색해, 검색 결과를 인터랙티브 테이블 형식으로 보여 줍니다. 검색 결과를 편하게 훑으면서 필요한 공식 자료를 찾을 수 있습니다.

::: tip
x smart 는 AI 모듈과 결합해 디스크 상태를 자동으로 분석할 수 있습니다
:::

## 더 알아보기

자세한 내용은 홈페이지를 방문해 보세요: https://x-cmd.com/mod/smart
