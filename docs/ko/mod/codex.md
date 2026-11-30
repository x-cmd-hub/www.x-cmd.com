---
url: /ko/mod/codex.md
---
# x codex

codex는 OpenAI가 개발한 터미널 기반 AI 프로그래밍 어시스턴트입니다.

OpenAI API에 연결하여 로컬 코드베이스를 파악하고, 셸 명령을 실행하며, 패치를 생성하고, 대화형 프롬프트를 통해 개발 작업을 지원합니다.

안전한 실행, 승인 전략, 컨텍스트 기반 코드 이해를 지원하여 강력한 AI 지원을 터미널에서 직접 제공함으로써 개발자 경험을 향상시킵니다.

프로젝트: https://github.com/openai/codex

## 예시

대화형 채팅 모드를 시작합니다

```sh
x codex
```

자연어 프롬프트로 코드를 생성합니다

```sh
x codex e "用 Rust 实现冒泡排序"
```

자연어로 기술된 명령을 실행합니다

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

지정된 API 키로 Codex에 로그인합니다

```sh
x codex login --api-key "OPENAI_API_KEY"
```

특정 모델로 Codex를 실행합니다

```sh
x codex --model gpt-4.1
```

생성된 명령을 읽기 전용 샌드박스에서 실행합니다

```sh
x codex --sandbox read-only
```

전체 자동 모드를 활성화합니다(실패할 때만 승인을 요청합니다)

```sh
x codex --full-auto
```

웹 검색을 활성화하고 최신 Rust 비동기 라이브러리를 조회합니다

```sh
x codex --search "最新的 Rust async 库"
```

사용자 수준 Codex 환경에 skill 메커니즘을 주입합니다

```sh
x codex skill
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x codex deepseek](/ko/mod/codex/deepseek.md) | codex를 시작하고 DeepSeek 모델에 연결합니다. |
| [x codex kimi](/ko/mod/codex/kimi.md) | codex를 시작하고 kimi k2 모델에 연결합니다. |
| [x codex zhipu](/ko/mod/codex/zhipu.md) | codex를 시작하고 zhipu 모델에 연결합니다. |
| [x codex minimax](/ko/mod/codex/minimax.md) | codex를 시작하고 MiniMax 모델에 연결합니다. |
| [x codex doubao](/ko/mod/codex/doubao.md) | codex를 시작하고 doubao 모델에 연결합니다. |
| [x codex skill](/ko/mod/codex/skill.md) | 사용자 수준 Codex에서 skill 메커니즘을 관리합니다 |
