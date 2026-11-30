---
url: /ko/mod/openclaw/cookbook-1.md
---

# openclaw 빠르게 설치하기

::: danger
⚠️ 보안 안내
OpenClaw(예전 이름 Clawdbot)와 그 에이전트 관련 기능에는 특정 위험이 따를 수 있습니다. 에이전트가 제어력을 잃거나 계속 돌게 되는 것을 막기 위해 X-CMD는 "최후의 수단" 도구 [`x gram`](https://x-cmd.com/mod/gram)을 제공합니다.

이 도구는 "비상 브레이크" 역할을 하며 다음 작업을 수행할 수 있습니다:
- 강제 회로 차단: 관련 에이전트 프로세스를 모두 즉시 종료
- 데이터 보존: 에이전트의 메모리 데이터를 보관
- 완전 정리: 자동 복구 위험을 없애기 위해 원래 런타임 디렉터리를 비움

관련 글: [[0201] Don't use clawdbot openclaw on root! x-cmd releases 0.7.15, one command to kill all running Agents](https://x-cmd.com/blog/260201)
:::

## 빠르게 훑어보기

```bash
# x-cmd를 설치하지 않았다면 이 명령을 실행하세요
eval "$(curl https://get.x-cmd.com)"

# macOS를 쓰는데 brew가 없다면 먼저 brew를 설치할 수 있습니다
x install brew

# openclaw와 일반 스킬에 필요한 최신 명령·환경을 설치합니다
x openclaw --install
```

## 상세 설명

### x-cmd를 설치하지 않았다면, 터미널을 열기만 하면 됩니다:

x-cmd는 사람 사용자와 AI 모두에게 강력한 기능을 제공하는 올인원 명령줄 툴킷입니다. 여러 도구의 설치 방법도 단순하게 만들어 줍니다.

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
설치 방법을 아직 모르겠다면 https://x-cmd.com/start를 참고하세요
:::

openclaw 모듈을 쓰려면 x-cmd의 더 새로운 버전이 필요할 수 있습니다. 다음을 실행하세요:

```bash
x upgrade beta
```

### clawdbot/openclaw 설치하기

clawdbot/openclaw를 더 잘 쓰도록 openclaw 모듈을 만들었습니다. 한 번의 클릭으로 설치하고 쓸 수 있습니다:

```bash
x openclaw --install
```

![openclaw-install](/ko/image/mod/openclaw.1_1.webp)

::: warning
이 명령은 openclaw뿐 아니라 openclaw를 실행하는 데 필요한 일반 명령 도구(통신 도구 등)도 함께 설치합니다. 게다가 macOS를 쓰고 있다면 macOS 전용 도구를 설치하기 위해 brew를 호출합니다
:::

brew가 없다면 `x i brew`를 실행해 brew를 빠르게 설치할 수 있습니다:

![install-brew](/ko/image/mod/openclaw.1_2.webp)

## 다음 단계 -- 설정

::: info
걱정하지 마세요, 이것도 간단합니다. 인내심만 좀 더 필요할 뿐입니다
:::
