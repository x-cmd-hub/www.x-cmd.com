---
url: /ko/mod/cwe/data.md
---
# x cwe data

로컬 CWE 캐시 관리 및 위치, 상태, 기본 URL 조회

## 예시

캐시 위치, 미러 및 카탈로그 경과 시간 표시

```sh
x cwe data status
```

MITRE에서 카탈로그를 다시 다운로드

```sh
x cwe data update
```

캐시 루트 디렉터리 출력

```sh
x cwe data root
```

fetcher가 통신하는 업스트림 기본 URL 출력

```sh
x cwe data base
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | 캐시 디렉터리, 미러 및 카탈로그 경과 시간 표시(기본 서브커맨드) |
| [x cwe data update](#x-cwe-data-update) | MITRE에서 카탈로그를 새로 고침(다시 다운로드 강제) |
| [x cwe data root](#x-cwe-data-root) | 디스크의 캐시 루트 경로 출력 |
| [x cwe data csv](#x-cwe-data-csv) | 캐시된 2000.csv의 디스크 경로 출력 |
| [x cwe data zip](#x-cwe-data-zip) | 캐시된 2000.csv.zip의 디스크 경로 출력 |
| [x cwe data base](#x-cwe-data-base) | 업스트림 기본 URL 출력(--tag에 따라 달라짐) |
| [x cwe data ensure](#x-cwe-data-ensure) | 카탈로그가 없거나 오래된 경우 다운로드(30일 TTL) |
| [x cwe data fetch](#x-cwe-data-fetch) | 단일 URL을 파일로 가져오기(탈출구) |


### x cwe data status

캐시 디렉터리, 미러 및 카탈로그 경과 시간 표시(기본 서브커맨드)


- **사용법**:

```sh
x cwe data status
```

### x cwe data update

MITRE에서 카탈로그를 새로 고침(다시 다운로드 강제)


- **사용법**:

```sh
x cwe data update|refresh
```

### x cwe data root

디스크의 캐시 루트 경로 출력


- **사용법**:

```sh
x cwe data root
```

### x cwe data csv

캐시된 2000.csv의 디스크 경로 출력


- **사용법**:

```sh
x cwe data csv
```

### x cwe data zip

캐시된 2000.csv.zip의 디스크 경로 출력


- **사용법**:

```sh
x cwe data zip
```

### x cwe data base

업스트림 기본 URL 출력(--tag에 따라 달라짐)


- **사용법**:

```sh
x cwe data base
```

### x cwe data ensure

카탈로그가 없거나 오래된 경우 다운로드(30일 TTL)


- **사용법**:

```sh
x cwe data ensure
```

### x cwe data fetch

단일 URL을 파일로 가져오기(탈출구)


- **사용법**:

```sh
x cwe data fetch
```