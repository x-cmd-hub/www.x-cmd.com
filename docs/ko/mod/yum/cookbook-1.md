---
url: /ko/mod/yum/cookbook-1.md
---

<Terminal demo="/mod/yum.en.json" size="large" />

# x yum - 강화된 yum 명령어

`yum` 은 CentOS, Fedora, RHEL 같은 Linux 배포판에서 널리 쓰이는 패키지 관리자입니다. `x-cmd` 의 `yum` 모듈은 네이티브 `yum` 명령어에 더 쓰기 편한 인터랙티브 인터페이스, 미러 소스 전환, 프록시 설정 같은 기능을 더해, 패키지 관리를 더 편리하고 효율적으로 만들어 줍니다. Linux 초보든 숙련된 시스템 관리자든, `x yum` 이 더 적은 노력으로 더 많은 일을 해내도록 도와 줍니다.

## 핵심 기능

::::ul
:::li 인터랙티브 패키지 설치 (x yum)
번거로운 명령어 입력과 작별하세요! x yum 은 직관적인 인터랙티브 목록을 제공해, 쓸 수 있는 패키지를 편하게 둘러보고 검색할 수 있습니다. 패키지를 고른 뒤에는 설치(install), 재설치(reinstall), 정보 보기(info), 소프트웨어 저장소 탐색 중 원하는 동작을 고를 수 있습니다. 이런 인터랙티브 방식은 새로운 사용자의 진입 장벽을 크게 낮추면서, 고급 사용자에게는 효율을 높여 줍니다
:::

:::li 빠른 미러 소스 전환 (x yum mirror)
x yum mirror 는 Alibaba Cloud, USTC, Tsinghua University 같은 국내 미러 소스로 쉽게 전환할 수 있게 해, 패키지 다운로드 속도를 크게 높여 줍니다
- `x yum mirror ls`: 사용 가능한 모든 미러 소스를 이름, URL, 코드와 함께 명확히 보여 줍니다
- `x yum mirror current`: 현재 쓰고 있는 미러 소스를 확인해 지금 설정이 어떤지 파악합니다
- `x yum mirror set <mirror-code>`: 지정한 미러 소스로 전환합니다 (예: x yum mirror set ali)
- `x yum mirror unset`: 공식 기본 소스로 되돌립니다. 필요할 때 원래 설정으로 돌아갈 수 있습니다
:::

:::li 유연한 프록시 설정 (x yum proxy)
x yum proxy 는 yum 의 프록시 설정을 편하게 관리해 줍니다. 기업 내부망에 있든 프록시를 통해 외부 리소스에 접근해야 하든 상관없습니다
- `x yum proxy use <proxy-address>`: 전역 프록시를 설정해 모든 yum 작업을 지정한 프록시를 거치게 합니다
- x yum proxy unuse: 전역 프록시 설정을 해제하고 직접 연결로 되돌립니다
- `x yum proxy try <proxy-address>`: 현재 shell 세션에서만 유효한 임시 프록시를 설정합니다. 테스트나 임시 필요에 편리합니다
- `x yum proxy untry`: 임시 프록시를 취소하고 이전 네트워크 설정으로 돌아갑니다
- `x yum proxy run <command>`: 지정한 명령을 프록시 환경에서 실행해 프록시를 통해 제대로 동작하도록 합니다
:::

:::li 네이티브 yum 명령어와의 매끄러운 연동
x yum 은 모든 네이티브 yum 명령어와 옵션에 완전히 호환되므로, 기존 습관을 바꿀 필요가 없습니다. root 권한이 필요한 명령어(설치, 제거 등)는 x yum 이 자동으로 sudo 를 사용합니다 — 사용자를 직접 바꾸거나 sudo 접두사를 붙일 필요 없이 비밀번호만 입력하면 됩니다
:::
::::

## 설치와 설정

x-cmd 의 yum 모듈을 쓰려면 먼저 x-cmd 를 설치해야 합니다. 설치 안내는 x-cmd 공식 문서를 참고하세요. 설치가 끝나면 x yum 은 추가 설정 없이 바로 쓸 수 있습니다.

## 상세 사용 예시

1. **인터랙티브 패키지 설치**:

    ```bash
    x yum
    ```

    인터랙티브 목록이 열립니다. 방향키로 둘러보고, 키워드를 입력해 검색하고, Enter 를 눌러 패키지를 고를 수 있습니다. 그다음 설치, 재설치, 정보 보기 등을 선택하면 됩니다.

2. **Alibaba Cloud 미러로 전환**:

    ```bash
    x yum mirror set ali
    ```

    yum 미러 소스를 Alibaba Cloud 로 전환해 패키지 다운로드를 빠르게 합니다.

3. **현재 미러 소스 보기**:

    ```bash
    x yum mirror current
    ```
    yum 이 지금 쓰고 있는 미러 소스 설정을 확인합니다.

4. **전역 프록시 설정**:

    ```bash
    x yum proxy use http://127.0.0.1:8234
    ```

    모든 yum 트래픽을 http://127.0.0.1:8234 프록시를 거치게 합니다.

5. **curl 패키지 설치**:

    ```bash
    x yum install curl
    ```

    네이티브 `sudo yum install curl` 와 효과가 같으면서 더 간결합니다.

6. **yum 도움말 정보 보기**:

    ```bash
    x yum --help
    ```
    또는
    ```bash
    x yum -h
    ```

## 자주 묻는 질문

::::ul
:::li 왜 일부 명령어는 비밀번호 입력을 요구하나요?
패키지 설치나 제거 같은 일부 yum 작업은 root 권한이 필요합니다. x yum 은 이 명령어 실행에 내부적으로 sudo 를 쓰기 때문에 비밀번호를 입력해야 합니다
:::

:::li x yum mirror 는 어떤 배포판을 지원하나요?
지금은 x yum mirror 가 주로 CentOS, Fedora, RHEL 을 지원합니다. 앞으로 더 많은 배포판을 지원할 예정입니다
:::

:::li x-cmd 와 yum 모듈은 어떻게 업데이트하나요?
x-cmd 는 보통 자체 업데이트 방식을 제공합니다. 업데이트 방법은 x-cmd 문서를 참고하세요
:::
::::

## 요약

x-cmd 의 yum 모듈은 인터랙티브 인터페이스, 미러 소스 전환, 프록시 설정 같은 기능을 제공해 yum 의 사용성과 편의성을 크게 높여 줍니다. Linux 초보든 숙련된 시스템 관리자든 `x yum` 이 패키지 관리 작업을 더 쉽고 효율적으로 만들어 줍니다. 이 안내가 x yum 을 빠르게 시작하고 더 나은 명령줄 경험을 누리게 하는 데 도움이 되길 바랍니다.
