---
url: /ko/mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[실험적] AI agent 세션 로그에서 턴을 기준으로 비용 및 효율 통계를 추출합니다


::: tip ⚠️ 실험적 기능
명령어 이름, 하위 명령 구조, 출력 필드 형식은 향후 버전에서 변경될 수 있습니다 — 프로덕션 스크립트에 사용하지 마세요.

피드백은 https://github.com/x-cmd/x-cmd 로 환영합니다
:::

::: tip stat은 AI 에이전트 세션 로그에서 turn 단위 구조화 통계를 추출하여 비용 정산과 효율 평가에 사용합니다.
turn = 사용자가 메시지를 본 시점부터 AI가 전체 응답(툴 호출 루프 포함)을 완료할 때까지입니다.

각 turn은 12개 필드를 출력합니다: input/output/thinking/cache 토큰 수, API 호출 횟수, 사람 대기 시간, human_ratio, human_message(사람 입력 텍스트, 작업 유형별 그룹화를 위한 의미 앵커) 등.
:::

::: tip 출력 형식은 대상에 따라 선택:
text   사람이 읽기 쉬움: 요약 + 모델별 사용량 + 참조된 turn + 이상치 + 하이라이트(기본값)

  brief  사람용, 간결: 한 화면 요약 + 라벨된 이상치 + 트렌드, 터미널/채팅 창용

  tsv    AI 에이전트용: 헤더 + 탭 구분, turn당 전체 필드, awk/Excel용

  json   AI 에이전트용: JSON 배열, turn당 전체 필드, jq/스크립트용
:::

::: tip 세션을 찾는 두 가지 방법(상호 배타):
&lt;file&gt;          JSONL 파일 경로를 직접 전달

  --session-id    세션 UUID 전달, ~/.claude/projects/ 아래에서 자동으로 찾음

                  cwd 기반 프로젝트 디렉터리를 먼저 찾고, 없으면 전체를 스캔
:::

::: tip
비용 추정 단위는 CNY입니다. 내장 가격표는 Claude / DeepSeek / GLM / MiniMax 주요 모델을 커버합니다.
:::

::: tip cross 하위 명령은 크로스 세션 통계를 제공 — 여러 세션의 JSONL을 한 번에 파싱하여 turn 단위 데이터를 출력합니다.
parse의 열에 session_id 열(추적용)을 추가하며, tsv / json만 지원합니다(text / brief 불가).

AI 에이전트는 tsv 출력을 받아 human_message로 작업을 분류한 뒤 awk로 집계합니다.

세션 선택: --session-id id1,id2,... (특정 세션) 또는 --all (모든 세션, 선택적 --since / --until / --project 필터).
:::

::: tip
pricing 하위 명령은 내장 모델 가격표를 출력합니다(CNY/백만 토큰). AI 에이전트는 pricing를 호출해 단가를 얻고 cross의 토큰 데이터를 곱해 비용을 추정합니다.
:::


## 예시

예제: UUID로 Claude Code 세션 파싱(사람이 읽기 쉬운 보고서)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

예제: 경로로 JSONL 파일 파싱

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

예제: AI 에이전트 컨텍스트용 간결 요약

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

예제: Excel/awk 처리용 TSV 내볰내기

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

예제: 모든 turn 표시(기본값: 참조된 것만)

```sh
x agent stat parse claude --session-id <uuid> --all
```

예제: 크로스 세션 통계 — 최근 30일간 모든 turn을 TSV로, AI 에이전트가 human_message로 작업 집계

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

예제: 크로스 세션 통계 — 여러 세션 UUID 지정, JSON 출력

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

예제: 크로스 세션 통계 — 프로젝트로 필터링, awk로 모델별 집계

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

예제: 내장 모델 가격표 출력(CNY/백만 토큰), AI 에이전트 비용 계산용

```sh
x agent stat pricing --format tsv
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | AI 에이전트 세션 로그를 파싱하고 turn 단위 통계 추출 |
| [x agent stat cross](#x-agent-stat-cross) | 크로스 세션 통계 — 여러 Claude Code 세션을 session_id 열이 있는 단일 turn 데이터 스트림으로 파싱, AI 에이전트가 human_message로 작업 집계 |
| [x agent stat pricing](#x-agent-stat-pricing) | 내장 모델 가격표 출력(CNY/백만 토큰), AI 에이전트의 크로스 세션 비용 계산용 |


### x agent stat parse

AI 에이전트 세션 로그를 파싱하고 turn 단위 통계 추출


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | Claude Code 세션 JSONL 파일 파싱 |


### x agent stat parse claude

Claude Code 세션 JSONL 파일 파싱


- **예시**:

예제: UUID로 파싱(가장 일반적, 파일 자동 위치)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

예제: 파일 경로로 파싱

```sh
x agent stat parse claude ./session.jsonl
```

예제: AI 사용용 간결 요약

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

예제: JSON 출력 + jq로 turn별 모델 추출

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

예제: 증분 파싱(첫 1MB 건너뛰기)

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

예제: 모든 turn 표시(housekeeping 포함)

```sh
x agent stat parse claude --session-id <uuid> --all
```

예제: 공유/내볰내기 시 사람 입력(코드, 비밀 등) 숨기기

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **사용법**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Claude Code 세션 JSONL 파일 경로(--session-id 대안) |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--session-id` |  | Claude Code 세션 UUID, ~/.claude/projects/ 아래에서 자동으로 찾음(&lt;file&gt; 대안) |
| `--offset` |  | 증분 파싱용 바이트 오프셋(이미 처리된 바이트 건너뛰기) |
| `--format` |  | 출력 형식 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--all` | 상세 테이블에 모든 turn 표시(기본값: 이상치/하이라이트에서 참조된 것만) |
| `--no-human-message` | human_message 필드 생략(tsv는 빈 셀, json은 null, 열/필드 구조는 동일). 출력 공유/내볰내기 시 사용 — 사람 입력에 코드, 비밀, 업무 텍스트가 포함될 수 있음. |


### x agent stat cross

크로스 세션 통계 — 여러 Claude Code 세션을 session_id 열이 있는 단일 turn 데이터 스트림으로 파싱, AI 에이전트가 human_message로 작업 집계


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | 여러 Claude Code 세션 JSONL 파일을 파싱하고 session_id가 있는 turn 단위 통계를 출력합니다. tsv / json 형식만 지원(사람용 보고서 없음); AI 에이전트 소비용으로 설계되었습니다. |


### x agent stat cross claude

여러 Claude Code 세션 JSONL 파일을 파싱하고 session_id가 있는 turn 단위 통계를 출력합니다. tsv / json 형식만 지원(사람용 보고서 없음); AI 에이전트 소비용으로 설계되었습니다.


- **예시**:

예제: 최근 30일간 모든 turn을 TSV로, AI 에이전트가 human_message로 작업 집계

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

예제: 여러 세션을 JSON으로

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

예제: 프로젝트 + 시간으로 필터링

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

예제: 출력 공유 시 사람 입력 숨기기

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **사용법**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--session-id` |  | 쉼표로 구분된 세션 UUID(--all 대안) |
| `--since` |  | Unix epoch 초; 첫 타임스탬프가 이 값보다 크거나 같은 세션만 포함(--all 필요) |
| `--until` |  | Unix epoch 초; 첫 타임스탬프가 이 값보다 작은 세션만 포함(--all 필요) |
| `--project` |  | 프로젝트 디렉터리 이름으로 정확히 필터링(--all 필요). 디렉터리 이름 = ~/.claude/projects/ 아래의 하위 디렉터리(cwd에서 /를 -로 대체) |
| `--format` |  | 출력 형식(tsv / json만 지원; text / brief는 미지원) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--all` | ~/.claude/projects/ 아래의 모든 세션 포함(--session-id 대안) |
| `--no-human-message` | human_message 필드 생략(tsv는 빈 셀, json은 null, 열/필드 구조는 동일). 출력 공유/내볰내기 시 사용 — 사람 입력에 코드, 비밀, 업무 텍스트가 포함될 수 있음. |


### x agent stat pricing

내장 모델 가격표 출력(CNY/백만 토큰), AI 에이전트의 크로스 세션 비용 계산용


- **예시**:

예제: 가격표를 TSV로 출력, awk 또는 AI 에이전트 참조용

```sh
x agent stat pricing --format tsv
```

예제: 가격표를 JSON으로 출력

```sh
x agent stat pricing --format json
```

- **사용법**:

```sh
x agent stat pricing [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--format` |  | 출력 형식 |
