---
url: /ko/mod/kimi/cookbook-1.md
---

# Claude Code보다 빠른, 국내 AI 프로그래밍 도우미 Kimi Code

Claude Code나 Cursor를 쓰는데 연결이 불안정하고 타임아웃이 자주 발생하나요?

오늘은 중국에서 바로 접근할 수 있고, 중국어 이해력이 더 뛰어나며, 터미널 조작도 더 뛰어난 선택지를 소개합니다 — **Kimi CLI**.

## Kimi CLI란?

Kimi CLI는 Moonshot AI가 출시한 터미널 AI 프로그래밍 에이전트입니다.

| 기능 | Claude Code | Cursor | Kimi CLI |
|---------|-------------|--------|----------|
| 네트워크 | VPN 필요 | VPN 필요 | **중국에서 접근 가능** |
| 중국어 | 보통 | 보통 | **더 뛰어남** |
| 터미널 | 제한적 | 없음 | **완전한 제어** |

## 설치

명령 하나면 됩니다:

```sh
x kimi
```

처음 실행하면 자동으로 설치됩니다. 업그레이드하려면:

```sh
x kimi --upgrade
```

## 핵심 장점

### 1. 중국에서 바로 접근, VPN 불필요

Claude Code와 Cursor는 모두 안정적인 VPN 연결을 요구합니다. Kimi CLI는 중국에서 바로 동작하며 응답이 더 빠르고 안정적입니다.

### 2. 더 뛰어난 중국어 이해력

국내 AI로서 Kimi는 중국어 지시를 더 정확하게 이해합니다:

```
帮我写一个批量重命名图片的脚本，按拍摄日期重命名
```

이 예시는 의도적으로 중국어로 작성되었습니다. "촬영 날짜" 같은 중국어 맥락을 Kimi가 Claude보다 더 잘 이해합니다.

### 3. 진정한 터미널 네이티브

`Ctrl-X`를 눌러 셸 명령 모드로 전환하면, AI가 원하는 터미널 명령을 그대로 실행해 줍니다:

```
帮我创建一个 React 项目并启动开发服务器
```

Kimi는 `npx create-react-app`, `npm install`, `npm start`를 순서대로 실행합니다 — 한 번에 끝납니다.

### 4. ACP 프로토콜 지원

네이티브 Agent Client Protocol을 지원해 Zed, JetBrains 같은 편집기와 매끄럽게 통합됩니다:

```json
{
  "agent_servers": {
    "Kimi Code CLI": {
      "command": "kimi",
      "args": ["acp"],
      "env": {}
    }
  }
}
```

## 비교 경험

### 시나리오: 에러 수정

**Cursor**: 편집기 열기 → 인덱싱 대기 → AI Chat 우클릭 → 에러 붙여넣기 → 30초 이상

**Kimi CLI**: "이 오류를 봐줘 TypeError: Cannot read property 'map' of undefined", 3초면 결과가 나옵니다.

### 시나리오: 스크립트 작성

Kimi는 중국어 지시를 더 잘 이해하고 복잡한 요구도 처리할 수 있습니다.

## Kimi CLI를 언제 쓸까

- 연결이 불안정하고 응답이 느릴 때
- 중국어 지시 이해가 필요한 일이 많은 경우
- 순수하게 터미널 조작만 하는 상황
- 더 빠른 응답 속도를 원하는 경우

## 요약

- 설치: `x kimi`
- 업그레이드: `x kimi --upgrade`
- 웹사이트: https://github.com/MoonshotAI/kimi-cli

유용하게 느껴지셨다면 좋아요와 공유 부탁드립니다～
