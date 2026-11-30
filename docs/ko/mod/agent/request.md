---
url: /ko/mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

단발성 비대화형 AI 간단 작업 — 프롬프트 전송 후 명령을 자동 실행하고 파일을 수정한 뒤 종료합니다


::: tip request와 job 선택:
- request: 일회성 질의응답, 예: "explain code", "generate regex"


- job: 자동 반복 실행이 필요한 복잡한 장기 작업, 예: "refactor entire module"
:::

::: tip 보안 및 권한 경고:
`x agent request`은 무인 실행을 위해 설계되었으며 내부적으로 AI 도구의 자동 실행 권한을 활성화합니다:


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi 등: 해당 yolo / auto-approve 모드



즉 AI는 명령 실행, 파일 읽기/쓰기, 코드 수정을 **확인 없이** 수행합니다.



격리된 환경, 컨테이너, CI 또는 백업된 로컬 프로젝트에서만 사용하는 것을 권장합니다.
:::


## 예시

예제: 일회성 질의응답 — 코드 설명

```sh
x agent request "Explain this code"
```

예제: 특정 AI 도구 + 코드 파일 첨부하여 검토

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

예제: 여러 파일 첨부하여 API 문서 생성

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

예제: 콘텐츠 생성 후 파일로 저장 (강제 덮어쓰기)

```sh
x agent request --output result.md --overwrite "Write a README"
```

예제: 스크립트 파싱을 위한 JSON 출력 요청

```sh
x agent request --json "List all exported functions in this module"
```

예제: 작업 디렉터리 바인딩, AI가 프로젝트 파일을 읽고 쓸 수 있음

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

예제: 간단한 변환 작업, 사고 생략으로 토큰 절약

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

예제: 읽기 전용 모드로 코드 분석, 파일 수정 및 명령 실행 금지

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

예제: 파일 읽기/쓰기는 허용하되 명령 실행은 금지

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

예제: 파이프 입력 + AI 분석

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## 사용법

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 프롬프트 내용, 자연어 작업 설명 지원 |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--harness` |  | AI 도구 지정 (기본 설정 재정의) |
| `-f`, `--file` |  | 파일을 프롬프트에 첨부; 파일 내용이 프롬프트에 삽입됨 (여러 번 사용 가능) |
| `-o`, `--output` |  | AI 응답을 지정 파일에 저장; --overwrite와 함께 사용하면 강제로 덮어씀 |
| `--tool` |  | AI가 할 수 있는 작업을 coarse 단위로 제한. 기본값 all은 제한 없음.

x-chat 및 claude harness에서만 지원되며, 다른 harness는 경고와 함께 무시합니다.

사용 가능한 값:
- all: 제한 없음 (기본값), 각 harness의 기존 자동 실행 권한 유지
- read-only: 읽기/검색만 (파일 읽기, grep/glob, 웹 검색); 파일 수정 및 명령 실행 금지
- read-write: read-only + 파일 읽기/쓰기 허용; 명령 실행 금지 |
| `--stdout-file` |  | AI 실행의 표준 출력을 파일에 캡처 |
| `--stderr-file` |  | AI 실행의 오류 출력을 파일에 캡처 |
| `--timeout` |  | 요청 시간 제한(초), 0은 제한 없음 |
| `--workspace` |  | 작업 디렉터리를 바인딩하고 상태 메모리 활성화; AI가 해당 디렉터리에 상태 파일 생성/읽기 가능 |
| `--session-desc` |  | 현재 세션의 설명 사용자 지정 |
| `--reference-workspace` |  | 외부 workspace를 읽기 전용 컨텍스트로 참조; 외부 디렉터리는 수정되지 않음 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--overwrite` | 기존 출력 파일 강제 덮어쓰기 (--output과 함께 사용) |
| `--debug` | 원시 JSON 및 이벤트 로그를 출력하여 문제 해결 |
| `--json` | AI에게 JSON 형식 출력 요청, 스크립트 파싱에 편리 |
| `--pipe` | 파이프/표준 입력에서 내용을 읽어 프롬프트에 추가 |
| `--new-workspace-session` | workspace를 바인딩하지만 매 request마다 새 세션 생성 |
| `--no-thinking` | AI 사고 과정을 건너뛰고 결과만 출력 (토큰 절약) |
