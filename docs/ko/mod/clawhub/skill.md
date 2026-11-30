---
url: /ko/mod/clawhub/skill.md
---
# x clawhub skill

스킬 관리 (검색/가져오기/게시/삭제/이전)

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | 최신 스킬 목록 보기 |
| [x clawhub skill search](#x-clawhub-skill-search) | ClawHub 스킬 마켓플레이스 검색 |
| [x clawhub skill get](#x-clawhub-skill-get) | 스킬 상세 정보 보기 |
| [x clawhub skill versions](#x-clawhub-skill-versions) | 스킬의 모든 버전 나열 |
| [x clawhub skill version](#x-clawhub-skill-version) | 특정 버전 상세 정보 보기 |
| [x clawhub skill scan](#x-clawhub-skill-scan) | 스킬 보안 스캔 결과 가져오기 |
| [x clawhub skill file](#x-clawhub-skill-file) | 스킬에서 파일 가져오기 |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | 스킬 관리 상태 가져오기 |
| [x clawhub skill publish](#x-clawhub-skill-publish) | 스킬 패키지 게시 (로그인 필요) |
| [x clawhub skill delete](#x-clawhub-skill-delete) | 스킬 삭제/복원 (로그인 필요) |
| [x clawhub skill rename](#x-clawhub-skill-rename) | 스킬 slug 이름 변경 (로그인 필요) |
| [x clawhub skill merge](#x-clawhub-skill-merge) | 두 스킬 병합 (로그인 필요) |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | 스킬 소유권 이전 관리 (로그인 필요) |


### x clawhub skill explore

최신 스킬 목록 보기


- **사용법**:

```sh
x clawhub skill explore [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--limit`, `-n` | 결과 수 (1-200, 기본값: 25) |
| `--sort` | 정렬 순서 (기본값: newest) |
| `--cursor` | 페이지네이션 커서 |
| `--non-suspicious-only` | 검토된 스킬만 반환 |
| `--json` | JSON 형식으로 출력 |


### x clawhub skill search

ClawHub 스킬 마켓플레이스 검색


- **사용법**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 검색어 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--highlighted-only` | 강조/추천된 스킬만 반환 |
| `--non-suspicious-only` | 검토된 스킬만 반환 |


### x clawhub skill get

스킬 상세 정보 보기


- **사용법**:

```sh
x clawhub skill get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


### x clawhub skill versions

스킬의 모든 버전 나열


- **사용법**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--limit`, `-n` | 페이지당 항목 수 |
| `--cursor` | 페이지네이션 커서 |


### x clawhub skill version

특정 버전 상세 정보 보기


- **사용법**:

```sh
x clawhub skill version <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |
| `#2` | 버전 문자열 |


### x clawhub skill scan

스킬 보안 스캔 결과 가져오기


- **사용법**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--version` | 버전 지정 |
| `--tag` | 태그 지정 |


### x clawhub skill file

스킬에서 파일 가져오기


- **사용법**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--filepath` | 파일 경로 |
| `--version` | 버전 지정 |
| `--tag` | 태그 지정 |


### x clawhub skill moderate

스킬 관리 상태 가져오기


- **사용법**:

```sh
x clawhub skill moderate <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


### x clawhub skill publish

스킬 패키지 게시 (로그인 필요)


- **사용법**:

```sh
x clawhub skill publish [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--slug` | 스킬 slug |
| `--version` | 버전 문자열 |
| `--archive` | 압축 파일 경로 |


### x clawhub skill delete

스킬 삭제/복원 (로그인 필요)


- **사용법**:

```sh
x clawhub skill delete|undelete <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


### x clawhub skill rename

스킬 slug 이름 변경 (로그인 필요)


- **사용법**:

```sh
x clawhub skill rename <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 현재 slug |
| `#2` | 새 slug |


### x clawhub skill merge

두 스킬 병합 (로그인 필요)


- **사용법**:

```sh
x clawhub skill merge <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 스킬 slug |
| `#2` | 원본 스킬 slug |


### x clawhub skill transfer

스킬 소유권 이전 관리 (로그인 필요)


- **예시**:

스킬 이전 시작

```sh
x clawhub skill transfer init my-skill target-user
```

스킬 이전 수락

```sh
x clawhub skill transfer accept my-skill
```

수신 대기 중인 이전 보기

```sh
x clawhub skill transfer incoming
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | 스킬 소유권 이전 시작 |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | 스킬 이전 수락 |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | 스킬 이전 거절 |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | 스킬 이전 취소 |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | 수신 대기 중인 이전 목록 보기 |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | 발신 대기 중인 이전 목록 보기 |


### x clawhub skill transfer init

스킬 소유권 이전 시작


- **사용법**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |
| `#2` | 대상 사용자 이름 |


### x clawhub skill transfer accept

스킬 이전 수락


- **사용법**:

```sh
x clawhub skill transfer accept <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


### x clawhub skill transfer reject

스킬 이전 거절


- **사용법**:

```sh
x clawhub skill transfer reject <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


### x clawhub skill transfer cancel

스킬 이전 취소


- **사용법**:

```sh
x clawhub skill transfer cancel <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 스킬 slug |


### x clawhub skill transfer incoming

수신 대기 중인 이전 목록 보기


- **사용법**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

발신 대기 중인 이전 목록 보기


- **사용법**:

```sh
x clawhub skill transfer outgoing
```