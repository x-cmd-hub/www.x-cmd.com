---
url: /ko/mod/claude/session.md
---
# x claude session

로컬 Claude Code 세션 관리

## 예시

FZF 앱을 실행해 로컬 세션을 대화형으로 탐색하고 관리 (`x claude sess fz` 의 별칭)

```sh
x claude sess
```

모든 프로젝트의 세션을 TSV 형식으로 나열

```sh
x claude sess ls -a -t
```

실제로 삭제하지 않고 세션 삭제 미리 보기

```sh
x claude sess rm --dry-run <sessionId>
```

지정된 여러 로컬 세션을 삭제

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

세션을 간결하고 읽기 쉬운 형태로 미리 보기

```sh
x claude sess preview <sessionId>
```

지정된 세션 내용을 기본 디렉터리에 추출

```sh
x claude sess extract --session <sessionId>
```

지정된 세션의 내용을 ./out 디렉터리로 추출

```sh
x claude sess extract --session <sessionId> --output ./out
```

현재 프로젝트 세션 데이터 내보내기

```sh
x claude sess export
```

현재 프로젝트 세션 데이터를 backup.tar.gz 파일로 내보내기

```sh
x claude sess export -p . -o backup.tar.gz
```

현재 프로젝트의 세션 데이터를 내보내 hub에 업로드

```sh
x claude sess export -o -
```

backup.tar.gz에서 세션 데이터를 현재 프로젝트로 가져옵니다

```sh
x claude sess import backup.tar.gz
```

backup.tar.gz의 세션 데이터를 지정한 프로젝트로 가져오기

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | FZF 앱을 실행해 로컬 세션을 대화형으로 탐색하고 관리 |
| [x claude session ls](#x-claude-session-ls) | 로컬에 저장된 세션 나열 |
| [x claude session rm](#x-claude-session-rm) | 지정된 로컬 세션 제거 |
| [x claude session cat](#x-claude-session-cat) | 지정된 세션의 대화 데이터 출력 |
| [x claude session preview](#x-claude-session-preview) | 세션을 간결하고 읽기 쉬운 형태로 미리 보기 |
| [x claude session extract](#x-claude-session-extract) | 세션 내용을 구조화된 디렉터리로 추출 |
| [x claude session export](#x-claude-session-export) | 프로젝트 세션 데이터를 백업 파일로 내보내기 |
| [x claude session import](#x-claude-session-import) | 백업 파일에서 세션 데이터를 프로젝트로 가져오기 |


### x claude session fz

FZF 앱을 실행해 로컬 세션을 대화형으로 탐색하고 관리


- **사용법**:

```sh
x claude session|sess fz
```

### x claude session ls

로컬에 저장된 세션 나열


- **사용법**:

```sh
x claude session|sess ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--all`, `-a` | 모든 프로젝트의 세션 나열 |
| `--project`, `-p` | 현재 프로젝트의 세션만 나열 |
| `--csv`, `-c` | 결과를 CSV 형식으로 출력 |
| `--tsv`, `-t` | TSV 형식으로 결과 출력 |
| `--json`, `-j` | 결과를 JSON 형식으로 출력 |


### x claude session rm

지정된 로컬 세션 제거


- **사용법**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 세션 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--forced`, `-f` | 확강 없이 강제 삭제 |
| `--dry-run` | 아무것도 삭제하지 않고 삭제될 항목만 표시 |


### x claude session cat

지정된 세션의 대화 데이터 출력


- **사용법**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 세션 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--full` | 전체 대화 출력 |
| `--part` | 첫 번째와 마지막 상호작용만 출력 |
| `--csv`, `-c` | 결과를 CSV 형식으로 출력 |
| `--tsv`, `-t` | TSV 형식으로 결과 출력 |
| `--json`, `-j` | 결과를 JSON 형식으로 출력 |


### x claude session preview

세션을 간결하고 읽기 쉬운 형태로 미리 보기


- **사용법**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 세션 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--full` | 전체 대화 미리보기 |
| `--part` | 첫 번째와 마지막 상호작용만 표시 |


### x claude session extract

세션 내용을 구조화된 디렉터리로 추출


- **사용법**:

```sh
x claude session|sess extract [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--session` |  | 세션 ID 지정 |
| `--output` |  | 출력 디렉터리 경로 지정 (선택 사항) |


### x claude session export

프로젝트 세션 데이터를 백업 파일로 내보내기


- **사용법**:

```sh
x claude session|sess export [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-p`, `--project` |  | 내보낼 프로젝트 경로 지정 |
| `-o`, `--output` |  | 출력 파일 경로 지정, hub 업로드 시 "-" 사용 |


### x claude session import

백업 파일에서 세션 데이터를 프로젝트로 가져오기


- **사용법**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 백업 파일 경로 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-p`, `--project` |  | 가져올 프로젝트 경로를 지정합니다 |
| `-i`, `--input` |  | 입력 백업 파일 경로 지정 |
