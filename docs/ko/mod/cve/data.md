---
url: /ko/mod/cve/data.md
---
# x cve data

로컬 CVE 캐시 관리 및 위치, 상태, 기본 URL 조회

## 예시

캐시 위치, 미러, 연도별 파일 경과 시간 표시

```sh
x cve data status
```

매니페스트와 모든 연도 파일을 병렬로 갱신

```sh
x cve data update
```

캐시 루트 디렉터리 표시

```sh
x cve data root
```

fetcher가 통신하는 업스트림 기본 URL 표시

```sh
x cve data base
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | 캐시 디렉터리, 미러, 연도별 파일 경과 시간 표시(기본 하위 명령) |
| [x cve data update](#x-cve-data-update) | 매니페스트와 모든 연도 파일 갱신 (HTTP/2 병렬) |
| [x cve data root](#x-cve-data-root) | 디스크의 캐시 루트 경로 표시 |
| [x cve data index](#x-cve-data-index) | 디스크의 index.tsv 경로 표시 |
| [x cve data year](#x-cve-data-year) | 해당 연도의 디스크 cve-YYYY.tsv 경로 표시 |
| [x cve data base](#x-cve-data-base) | 업스트림 기본 URL 표시(--tag / --ghproxy에 따라 달라짐) |
| [x cve data ensure-index](#x-cve-data-ensure-index) | index.tsv가 없거나 오래된 경우 다운로드(TTL 1일) |
| [x cve data ensure-year](#x-cve-data-ensure-year) | cve-YYYY.tsv가 없거나 오래된 경우 다운로드(당년 TTL 1일, 과거 연도 30일) |
| [x cve data ensure-years](#x-cve-data-ensure-years) | curl 호출 한 번으로 여러 연도를 일괄 다운로드(HTTP/2 멀티플렉싱) |
| [x cve data fetch](#x-cve-data-fetch) | 단일 URL을 파일로 가져오기(고급 인터페이스) |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | 여러 URL을 병렬로 가져오기(고급 인터페이스) |


### x cve data status

캐시 디렉터리, 미러, 연도별 파일 경과 시간 표시(기본 하위 명령)


- **사용법**:

```sh
x cve data status
```

### x cve data update

매니페스트와 모든 연도 파일 갱신 (HTTP/2 병렬)


- **사용법**:

```sh
x cve data update|refresh
```

### x cve data root

디스크의 캐시 루트 경로 표시


- **사용법**:

```sh
x cve data root
```

### x cve data index

디스크의 index.tsv 경로 표시


- **사용법**:

```sh
x cve data index
```

### x cve data year

해당 연도의 디스크 cve-YYYY.tsv 경로 표시


- **사용법**:

```sh
x cve data year <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 4자리 연도, 예: 2024 |


### x cve data base

업스트림 기본 URL 표시(--tag / --ghproxy에 따라 달라짐)


- **사용법**:

```sh
x cve data base
```

### x cve data ensure-index

index.tsv가 없거나 오래된 경우 다운로드(TTL 1일)


- **사용법**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

cve-YYYY.tsv가 없거나 오래된 경우 다운로드(당년 TTL 1일, 과거 연도 30일)


- **사용법**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

curl 호출 한 번으로 여러 연도를 일괄 다운로드(HTTP/2 멀티플렉싱)


- **사용법**:

```sh
x cve data ensure-years
```

### x cve data fetch

단일 URL을 파일로 가져오기(고급 인터페이스)


- **사용법**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

여러 URL을 병렬로 가져오기(고급 인터페이스)


- **사용법**:

```sh
x cve data fetch-parallel
```