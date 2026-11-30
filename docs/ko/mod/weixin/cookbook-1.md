---
url: /ko/mod/weixin/cookbook-1.md
---

# x weixin - WeChat ClawBot 연동

개발자에게 가장 의지가 바닥나는 순간은 버그를 고치는 일이 아니라 기다리는 일입니다.

에이전트가 작업을 끝내기를 기다리고, 수백 GB짜리 데이터베이스 마이그레이션이 완료되기를 기다리고, 아주 느린 빌드가 패키징되기를 기다립니다. 계속 확인하면서, 중간에 프로세스가 에러 나지 않을까 전전긍긍합니다.
여러 실험을 동시에 돌리고 있다면, 가장 힘든 부분은 진행 상황을 확인하려고 열몇 개의 탭을 오가는 것입니다.

`x weixin` 은 에이전트와 자동화 워크플로를 위해 설계됐습니다. 에이전트나 자동화 작업이 끝나면 실행 보고서, 만들어진 차트, 심지어 예외 스크린샷까지 WeChat 으로 바로 보내세요.

![x weixin send](/ko/image/mod/weixin_send.1.webp)

## 흔한 시나리오

Claude Code, Codex 같은 에이전트가 작업을 마치면 WeChat 알림을 자기 자신에게 보내세요 — 화면을 계속 쳐다볼 필요가 없습니다.

```bash
# 작업 성공 시 알림
x weixin send --text "✅ 작업이 완료되었습니다"
```

CI/CD 파이프라인과 연동해 실시간 코드 배포와 테스트 결과 푸시 알림을 구현하면 팀 협업이 더 효율적이 됩니다.

```bash
# 배포 성공 시 알림
x weixin send --text "🚀 프로젝트가 성공적으로 배포되었습니다, 버전: v1.2.3"
```

## 초기 설정

`x weixin` 을 쓰기 전에 봇 계정을 인증해야 합니다.
다음 명령어를 실행하고 WeChat 으로 QR 코드를 스캔하세요.

```sh
x weixin login
```

로그인에 성공하면 자격 증명이 로컬에 자동으로 저장되므로, 다음부터 다시 로그인할 필요가 없습니다.

![x weixin login](/ko/image/mod/weixin_login.webp)

## 멀티미디어 메시지 보내기

텍스트뿐 아니라 `x weixin` 은 이미지, 파일, 영상도 보낼 수 있습니다.

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## 메시지 청취: 자동화된 상호작용 켜기

`x weixin` 은 메시지 청취도 구현했습니다. 롱 폴링을 통해 봇으로 들어온 메시지를 실시간으로 받을 수 있어, 다양한 자동화된 상호작용을 구현할 수 있습니다.

```sh
x weixin listen poll
```

메시지 청취를 시작하면 봇이 들어오는 메시지를 계속 감시합니다. 메시지 내용에 따라 스크립트를 작성해 자동 응답, 다른 작업 트리거 등을 구현할 수 있습니다.

![x weixin send](/ko/image/mod/weixin_send.2.webp)

## 더 알아보기

`x weixin` 은 추가로 유용한 기능들을 제공합니다:

::::ul
:::li 설정 관리 (`--cfg`)
토큰, 기본 파라미터 등 봇 설정을 관리합니다
:::

:::li 프로파일 관리 (`--cur`)
사용 사례별로 별도의 설정 프로파일을 만듭니다
:::

:::li 빠른 전송 (`send`)
`x weixin send` 는 `x weixin bot send` 의 축약형입니다
:::
::::
