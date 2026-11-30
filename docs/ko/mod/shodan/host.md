---
url: /ko/mod/shodan/host.md
---
# x shodan host

도메인 정보 보기 및 검색

## 예시

Shodan을 사용해 Apple 관련 데이터를 다운로드합니다. (기본값은 x_shodan_data.json 파일입니다.)

```sh
x shodan download --limit 10 apple
```

다운로드한 데이터에서 포트 정보를 추출하고 결과를 CSV 형식으로 출력합니다.

```sh
x shodan host csv -f x_shodan_data.json port
```

Shodan 도구를 사용하여 지정된 호스트(8.8.8.8)의 정보를 나열

```sh
x shodan host ls 8.8.8.8
```

Shodan으로 baidu.com을 검색하고 패싯(차원) "80"으로 결과를 필터링합니다

```sh
x shodan search --facet 80 baidu.com
```

결과 총 개수를 반환합니다

```sh
x shodan host count google.com
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | 정보를 확인하기 위한 대화형 UI |
| [x shodan host ll](#x-shodan-host-ll) | 정보를 확인하기 위한 터미널 표 |
| [x shodan host csv](#x-shodan-host-csv) | JSON 데이터를 CSV 형식으로 변환하고 관련 정보를 추출하기 |
| [x shodan host count](#x-shodan-host-count) | 결과 총 개수를 반환합니다 |
| [x shodan host search](#x-shodan-host-search) | Shodan에서 호스트 검색 |
| [x shodan host download](#x-shodan-host-download) | 검색 결과를 다운로드하여 JSON 파일로 저장 |


### x shodan host ls

정보를 확인하기 위한 대화형 UI


- **사용법**:

```sh
x shodan host ls
```

### x shodan host ll

정보를 확인하기 위한 터미널 표


- **사용법**:

```sh
x shodan host ll
```

### x shodan host csv

JSON 데이터를 CSV 형식으로 변환하고 관련 정보를 추출하기


- **사용법**:

```sh
x shodan host csv [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | JSON 파일 또는 압축 파일의 경로 |


### x shodan host count

결과 총 개수를 반환합니다


- **사용법**:

```sh
x shodan host count
```

### x shodan host search

Shodan에서 호스트 검색


- **사용법**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Shodan 검색 쿼리 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--facet` | 요약 정보를 가져올 속성의 쉼표 구분 목록 |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | 모든 검색 패싯 나열 |
| [x shodan host search filter](#x-shodan-host-search-filter) | 검색 중 사용할 수 있는 모든 필터 옵션 나열 |


### x shodan host search facet

모든 검색 패싯 나열


- **사용법**:

```sh
x shodan host search facet
```

### x shodan host search filter

검색 중 사용할 수 있는 모든 필터 옵션 나열


- **사용법**:

```sh
x shodan host search filter
```

### x shodan host download

검색 결과를 다운로드하여 JSON 파일로 저장


- **사용법**:

```sh
x shodan host download [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 검색 쿼리 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--limit` | 다운로드할 항목의 최대 개수입니다. |
| `--all` | 모두 다운로드 |
| `--file` | 파일 이름 |
