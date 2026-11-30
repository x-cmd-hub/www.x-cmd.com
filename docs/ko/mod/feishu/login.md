---
url: /ko/mod/feishu/login.md
---
# x feishu login

QR 코드를 스캔하여 Feishu 봇을 만들기 위한 로그인


::: tip Feishu 봇 로그인 (x feishu login)
용도: Feishu 앱에서 QR 코드를 스캔하여 Feishu 스마트 봇을 생성합니다

이 명령은 app_id와 app_secret를 가져와 자동으로 설정에 저장합니다

로그인에 성공하면 스마트 봇 기능을 바로 사용할 수 있습니다



실행 환경 자동 감지:

  대화형 터미널 - 블로킹 모드로 QR 스캔을 기다린 뒤 설정을 저장합니다

  비대화형 환경(에이전트/파이프) - 논블로킹 모드로 QR 코드와 세션을 즉시 반환합니다



에이전트 작업 흐름:
  1. x feishu login          - QR 코드 가져오기
  2. x feishu login --check   - 상태 확인. 스캔 성공 시 설정을 저장합니다
:::


## 예시

QR 코드를 스캔하여 로그인하고 Feishu 봇 만들기

```sh
x feishu login
```

로그인 상태 확인(에이전트 모드)

```sh
x feishu login --check
```

## 사용법

```sh
x feishu login
```