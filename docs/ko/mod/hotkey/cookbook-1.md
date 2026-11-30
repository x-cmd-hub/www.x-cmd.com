---
url: /ko/mod/hotkey/cookbook-1.md
---

# 명령어를 못 쓰겠나요? Ctrl+X를 눌러 AI의 도움을 받아보세요

터미널에서 명령어를 입력하다 보면 이런 상황에 빠지지 않나요?

- 명령어 인자가 너무 복잡해서 기억이 안 나나요?
- 오타 하나 때문에 에러가 한 화면씩 쏟아지는데 원인을 모르겠나요?
- Google 검색에 반 시간을 쓴 뒤에도 올바른 문법을 확신할 수 없나요?

**Ctrl+X를 누르고 AI의 도움을 받으세요!** x-cmd에서 제공하는 터미널 AI 도우미 기능입니다. 단축키 하나를 누르고 필요한 것을 설명하면, AI가 올바른 명령어를 알려 줍니다.

## 빠른 시작

```bash
# AI 도우미 설정
x hotkey co init

# AI 도우미를 Ctrl+X 단축키에 연결
x hotkey use co
```

활성화한 뒤에는 **명령어 에러를 만나거나 어떻게 적어야 할지 모를 때마다 Ctrl+X를 누르세요**.

## 활용 시나리오

### 시나리오 1: 명령어를 쓸 수 없을 때

3일 전에 수정된 파일을 삭제하고 싶은데 `find` 명령어의 인자가 기억나지 않는다면, **Ctrl+X**를 눌러 AI 도우미를 부르고 요청을 입력하세요:

```
🤖: 3일 전에 수정된 파일을 삭제하고 싶어요
```

AI가 바로 올바른 명령어를 알려 줍니다:

```bash
find . -mtime +3 -type f -exec rm {} \;
```

### 시나리오 2: 에러 메시지를 이해할 수 없을 때

`docker` 명령어를 실행했는데 영어 에러가 한 화면씩 쏟아져 막막합니다:

```
$ docker run nginx
docker: Error response from daemon: driver failed programming external connectivity on endpoint web:
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use.
```

**Ctrl+X**를 눌러 AI를 부르고 에러 메시지를 붙여 넣으세요:

```
🤖: 이 에러는 무슨 뜻인가요? 어떻게 고치나요?
```

AI가 바로 원인을 분석하고 해결책을 제시합니다:

```
포트 80이 사용 중입니다. 사용 중인 프로세스를 종료하거나 다른 포트를 사용하세요:
docker run -p 8080:80 nginx
```

**에러 메시지를 복사해서 Google에 검색할 필요가 더 이상 없습니다!**

### 시나리오 3: 플랫폼을 넘나드는 명령어

직장에서는 macOS, 집에서는 Linux 서버를 쓰는데 어떤 명령어 인자는 서로 다릅니다:

```
$ tar -I pigz -cf archive.tar.gz folder/
tar: unrecognized option '-I'
```

**Ctrl+X**를 눌러 AI를 부르고 문제를 설명하세요:

```
🤖: 이 명령어가 macOS에서는 왜 동작하지 않나요?
```

AI가 macOS 환경임을 알고 호환되는 대안을 제시합니다:

```
macOS에는 pigz가 없습니다. 기본 내장된 gzip을 사용하세요:
tar -czvf archive.tar.gz folder/
```

## 브라우저 검색과 비교

| 상황 | 브라우저 검색 | Ctrl+X 누르기 |
|----------|---------------|--------------|
| 명령어 문법 찾기 | "linux 3일 전에 수정된 파일 삭제"를 검색해 결과 스크롤하며 어느 쪽이 맞는지 비교 | 원하는 것을 설명하면 AI가 바로 답을 알려 줍니다 |
| 에러 해결 | 에러 복사 → 검색창에 붙여넣기 → 블로그 찾기 → 해결책 비교 | 에러를 AI에 붙여넣기 → 즉시 해결책 |
| 인자 사용법 확인 | "tar 명령어 인자" 검색 → 긴 man 페이지 읽기 | AI에게 물어보기 → 간단한 중국어 설명 |

**얻는 효율:**
- 창을 바꿀 필요가 없습니다(브라우저 ↔ 터미널)
- 스크롤해서 지날 광고나 스팸이 없습니다
- AI가 사용자의 시스템을 알고 있어 더 정확한 답변을 줍니다

## 자주 묻는 질문

### Q: Ctrl+X를 눌러도 아무 반응이 없나요?

- 먼저 `x hotkey use co`를 실행해 기능을 활성화하세요
- Bash 3.x는 Ctrl+X를 두 번 눌러야 합니다. Bash 4.x/Zsh는 한 번이면 됩니다
- Bash나 Zsh를 사용하고 있는지 확인하세요

### Q: API 키를 설정해야 하나요?

네. 처음 사용할 때 AI 제공자(OpenAI, Claude 등)의 API 키를 설정하라고 안내합니다.

### Q: 어떤 AI 제공자를 지원하나요?

주요 AI 서비스를 지원합니다: OpenAI, Claude, DeepSeek, Gemini, Tongyi Qianwen 등.
