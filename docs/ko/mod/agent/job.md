---
url: /ko/mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

장기 반복 작업 관리(생성, 실행, 모니터링, 중지)


::: tip job 워크플로우 설명:
1. run이 작업을 생성하면 AI가 실행 계획을 자동 생성하고 반복 실행합니다
2. 각 반복에서 AI는 하나의 하위 작업을 실행하고 진행 상황을 업데이트합니다
3. 모든 하위 작업이 완료되거나 max-iterations에 도달하면 중지하고 DONE.md를 생성합니다
4. status로 언제든지 진행 상황을 확인하고, stop으로 강제 종료할 수 있습니다



init, iter, exec는 내부 구현입니다. 사용자는 run을 통해 작업을 생성합니다.
:::

::: tip job-id 사용 팁:
- 사용자 지정 ID: `x agent run --job-id fix-bug-123 "Fix login"`
- 명령 간 추적: `run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- 기본 ID: 타임스탬프 형식(예: 260527_193035)
:::

::: tip 출력 형식 선택:
- 기본값(tty): 선택 가능한 작업이 있는 대화형 테이블
- --tsv: 탭으로 구분, CLI 필터링에 적합 `x agent job ls --active | grep error`
- --yml: YAML 구조화, AI 파싱 및 스크립팅에 적합
- --csv: 쉼표로 구분, Excel 호환
:::


## 예시

예제: 작업을 생성하고 실행하여 완료까지 자동 반복

```sh
x agent run "Refactor authentication module"
```

예제: job-id + 반복 횟수 제한 지정으로 추적이 쉬움

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

예제: 활성 작업의 YAML 목록(AI 파싱 가능)

```sh
x agent job ls --yml --active
```

예제: 작업의 전체 상태 보기(파일 목록과 실행 상태를 포함한 YAML)

```sh
x agent job status --job-id auth-fix --yml
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | 여러 형식과 필터로 모든 작업 나열 |
| [x agent job status](#x-agent-job-status) | 단일 작업의 상세 상태 보기(진행 상황, 반복, 파일, 실행 상태).

tty에서는 색상 강조, --yml에서는 순수한 구조화된 데이터. |
| [x agent job run](#x-agent-job-run) | 미리 정의된 에이전트 설정으로 작업을 실행하고 프롬프트를 자동으로 작성하여 실행합니다. |
| [x agent job stop](#x-agent-job-stop) | 지정된 작업의 백그라운드 프로세스 중지(작업 상태는 유지) |
| [x agent job retry](#x-agent-job-retry) | 기존 작업을 다시 실행하고 설명/구성을 유지하며 이전 실행 상태를 지웁니다 |
| [x agent job rm](#x-agent-job-rm) | 지정된 작업 디렉터리 삭제(실행 중인 작업은 먼저 중지해야 함) |


### x agent job ls

여러 형식과 필터로 모든 작업 나열


- **예시**:

예제: 터미널에서는 대화형 선택, 그 외에는 TSV 출력

```sh
x agent job ls
```

예제: 활성 작업의 YAML 목록(AI가 읽기 쉬움)

```sh
x agent job ls --active --yml
```

예제: 완료된 작업을 CSV로 내보내기

```sh
x agent job ls --completed --csv > done.csv
```

예제: 실패한 작업의 YAML 목록

```sh
x agent job ls --failed --yml
```

예제: 사용자 지정 디렉터리의 작업 보기

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **사용법**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--job-dir` |  | 작업의 상위 디렉터리 지정(기본값 ~/.x-cmd/data/agent/job/) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--active` | 활성 작업만 표시(PLAN.md 있음, DONE.md 없음) |
| `--completed` | 완료된 작업만 표시(DONE.md 있음) |
| `--failed` | 실패한 작업만 표시(ERROR.md 있음 또는 종료 코드 0이 아님) |
| `--csv` | CSV 형식(Excel 가져오기에 적합) |
| `--tsv` | TSV 형식(비 tty 기본값, 파이프 처리에 적합) |
| `--yml` | YAML 형식(구조화되어 AI 파싱 및 스크립팅에 적합) |
| `--app` | 대화형 앱 모드(tty 기본값, 클릭으로 보기/삭제) |


### x agent job status

단일 작업의 상세 상태 보기(진행 상황, 반복, 파일, 실행 상태).

tty에서는 색상 강조, --yml에서는 순수한 구조화된 데이터.



::: tip status 출력 필드 설명:
- job/jobdir: 작업 ID 및 전체 디렉터리 경로
- status: 작업 상태(active/completed/failed/interrupted/unknown)
- running: 백그라운드 프로세스 생존 여부(worker isalive로 감지)
- progress: 완료율과 TODO 진행 상황
- iteration: 현재 / 최대 반복 횟수
- ai: AI 상태, 작업 유형, 종료 신호, 권장 사항
- stats: 수정된 파일 수, 테스트 상태, 응답 수
- time: 생성 및 업데이트 타임스탬프
- core_files: 핵심 파일 목록(AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md 등)
- response_files: 과거 반복의 응답 파일 목록

--yml 안정 필드: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description status 값: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **예시**:

예제: 가장 최근 작업 상태 보기(컬러)

```sh
x agent job status
```

예제: job-id 지정, YAML 출력(AI 파싱 가능)

```sh
x agent job status --job-id mytask --yml
```

예제: 디렉터리 경로로 보기

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

예제: 상태를 가져와 AI로 요약

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

예제: LLM 최적화 형식(읽기 가이드 및 DONE.md 내용 포함)

```sh
x agent job status --llms
```

- **사용법**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 작업 디렉터리 경로(위치 인수, --job-dir 대안) |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--job-dir` |  | 작업 디렉터리 경로 지정 |
| `--job-id` |  | 작업 ID 지정(가장 편리, 전체 경로 불필요) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yml` | 순수 YAML 출력 강제(색상 없음, 구조화, AI 친화적) |
| `--llms` | LLM 최적화 출력(사전 읽기 가이드 + YAML 데이터 + DONE.md 내용 자동 임베딩) |


### x agent job run

미리 정의된 에이전트 설정으로 작업을 실행하고 프롬프트를 자동으로 작성하여 실행합니다.



::: tip 바로 가기 별칭: `x agent run`은 `x agent job run`과 동일
전체 매개변수와 예제는 `x agent run --help` 참조
:::


- **사용법**:

```sh
x agent job run
```

### x agent job stop

지정된 작업의 백그라운드 프로세스 중지(작업 상태는 유지)


- **예시**:

예제: 지정된 작업 중지

```sh
x agent job stop --job-id job-260527_193035
```

예제: 첫 번째 실행 중인 작업 중지

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **사용법**:

```sh
x agent job stop [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--job-id` |  | 중지할 작업 ID |


### x agent job retry

기존 작업을 다시 실행하고 설명/구성을 유지하며 이전 실행 상태를 지웁니다


- **예시**:

예제: 기존 작업 my-task 다시 실행

```sh
x agent job retry --job-id my-task
```

예제: 기존 플랜 유지하며 다시 실행

```sh
x agent job retry --job-id my-task --keep-plan
```

- **사용법**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--job-id` |  | 다시 실행할 작업 ID(이미 존재해야 함) |
| `--job-dir` |  | 작업의 상위 디렉터리 지정 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--keep-plan` | 기존 PLAN.md 유지, 다시 생성하지 않음 |
| `--max-iterations` | 다시 실행할 때 최대 반복 횟수 |
| `--harness` | AI harness 지정 |


### x agent job rm

지정된 작업 디렉터리 삭제(실행 중인 작업은 먼저 중지해야 함)


- **예시**:

예제: 작업 my-task 삭제

```sh
x agent job rm --job-id my-task
```

- **사용법**:

```sh
x agent job rm [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--job-id` |  | 삭제할 작업 ID |
| `--job-dir` |  | 작업의 상위 디렉터리 지정 |
