---
url: /ko/mod/openclaw.md
---
# x openclaw

OpenClaw은 사용자의 기기에서 로컬로 실행되는 개인 AI 어시스턴트입니다.

이 모듈은 원클릭 환경 초기화를 제공하며 OpenClaw와 최신 의존성을 자동으로 감지하고 설치합니다.

프로젝트: https://github.com/openclaw/openclaw

## 예시

최신 버전에 필요한 모든 의존성과 함께 OpenClaw을 설치한다.

```sh
x openclaw --install
```

OpenClaw을 WXwork과 연동하도록 설정한다

```sh
x openclaw --setup qywx
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x openclaw --install](/ko/mod/openclaw/--install.md) | OpenClaw과 최신 환경 의존성을 설치한다. |
| [x openclaw --uninstall](/ko/mod/openclaw/--uninstall.md) | 바이너리, 게이트웨이 서비스, 설정 파일, 작업 공간을 포함하여 OpenClaw을 제거한다. |
| [x openclaw --setup](/ko/mod/openclaw/--setup.md) | OpenClaw의 모델, 채팅 소프트웨어 등을 빠르게 설정한다. |
| [x openclaw service](/ko/mod/openclaw/service.md) | 게이트웨이 서비스 관리 |
