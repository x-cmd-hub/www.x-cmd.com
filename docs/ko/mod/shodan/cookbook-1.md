---
url: /ko/mod/shodan/cookbook-1.md
---

# x shodan - Shodan 명령줄 인터페이스

`x shodan`은 `x-cmd`를 기반으로 만든 Shodan 명령줄 인터페이스로, Shodan API 를 편리하게 사용해 네트워크 정보를 검색하고 분석할 수 있습니다. 주로 posix shell, awk, curl 로 구현되어 있습니다.

## 초기 설정과 API 키

`x shodan`을 쓰기 전에 Shodan API 키가 필요합니다. [Shodan 공식 웹사이트](https://account.shodan.io/)에서 API 키를 발급받을 수 있습니다.

키를 발급받은 뒤에는 두 가지 방법으로 설정할 수 있습니다:

**방법 1: 인터랙티브 초기화**

`x shodan init` 명령어를 실행하면 프로그램이 API 키 입력을 안내하고 로컬 설정 파일에 저장해 줍니다.

```bash
x shodan init
```

**방법 2: 명령줄 설정**

`--cfg` 파라미터로 API 키를 직접 지정합니다:

```bash
x shodan --cfg key=<your_API_key>
```

`--cfg` 파라미터로 프록시도 설정할 수 있습니다:

```bash
x shodan --cfg proxy=<your_proxy_address>
```

현재 설정 확인하기:

```bash
x shodan --cfg cat
```

## 주요 기능

`x shodan`은 풍부한 기능을 제공해 Shodan API 의 상당 부분을 다룹니다. 그 일부를 나열하면 다음과 같습니다:

### 호스트 정보 검색

`host` 명령어로 호스트 정보를 검색합니다. 여러 가지 검색 조건을 지정할 수 있습니다:

```bash
x shodan host <search_keyword>
```

예를 들어 22번 포트가 열려 있는 모든 호스트를 찾으려면:

```bash
x shodan host port:22
```

`--|search` 명령어는 `x shodan host search`의 축약형입니다:

```bash
x shodan --|search port:22
```

`--facet` 파라미터로 요약 정보를 얻고 싶은 속성을 지정할 수 있습니다:

```bash
x shodan --|search --facet country,os port:22
```

사용 가능한 모든 검색 facet 나열하기:

```bash
x shodan --|search facet
```

검색에서 필터링할 수 있는 모든 옵션 나열하기:

```bash
x shodan --|search filter
```

### 현재 IP 주소 확인하기

`ip` 또는 `myip` 명령어로 현재 호스트의 외부 IP 주소를 확인합니다:

```bash
x shodan ip
```

### 인터넷 데이터베이스 조회 (InternetDB)

`idb` 또는 `internetdb` 명령어로 주어진 IP 주소의 정보를 Shodan 인터넷 데이터베이스에서 조회합니다:

```bash
x shodan idb <IP_address>  # 예: x shodan idb 8.8.8.8
```

IP 주소를 넘기지 않으면 프로그램이 자동으로 `x shodan ip` 로 현재 호스트의 외부 IP 를 알아내어 조회합니다.

### DNS 조회

`dns` 명령어로 도메인 이름에 대응하는 IP 주소를 조회합니다:

```bash
x shodan dns res <domain>  # 예: x shodan dns res google.com
```

### DuckDuckGo 로 Shodan 검색하기

`x shodan`은 DuckDuckGo를 사용해 Shodan 공식 웹사이트의 정보를 검색하는 두 가지 단축 명령어를 제공합니다:

- `x shodan :|ddgo <keyword>`: Shodan 공식 웹사이트에서 관련 정보를 검색합니다.
- `x shodan ::|ddai <keyword>`: DuckDuckGo 와 AI 모듈을 함께 써서 Shodan 소프트웨어 관련 내용을 요약합니다.

### 그 밖의 기능

`x shodan`은 다음과 같은 다른 기능도 많이 제공합니다:

::::ul
:::li 스캔 관리 (scan)
Shodan 스캔 작업을 만들고 관리하고 조회합니다
:::

:::li 네트워크 알림 관리 (alert)
네트워크 알림을 만들고 관리하고 조회합니다
:::

:::li 트렌드 분석 (trend)
Shodan 이력 결과를 월 단위로 분석해 봅니다
:::

:::li CVE 확인 (cve)
특정 제품에 취약점이 있는지 검사합니다
:::

:::li CPE 조회 (cpe)
지정한 제품에 대한 CPE 2.3 사전을 가져옵니다
:::

:::li 지리 정보 (geo)
서로 다른 지리적 위치에서 ping 또는 DNS 조회
:::

:::li 쿼리 검색 (query)
고급 검색 쿼리를 수행합니다
:::

:::li 계정 관리 (account management)
계정 상태 확인, 프록시 설정 등을 합니다
:::
::::

## 더 알아보기

더 자세한 사용법과 예시는 `x shodan --help` 명령어를 참고하거나 [x-cmd 문서](https://x-cmd.com/) (추가 예정)를 방문해 보세요.

::: warning
Shodan API 를 사용할 때는 해당 서비스의 약관과 정책을 준수해야 합니다
:::
