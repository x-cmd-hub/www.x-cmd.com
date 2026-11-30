---
url: /ko/mod/shodan.md
---
# x shodan

shodan 명령줄 인터페이스는 x-cmd를 기반으로 하며 주로 posix shell, awk, curl을 사용합니다.


::: tip
- Shodan API 키 얻기: https://account.shodan.io/
- 대화형 환경에서 `x shodan init` 로 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다.
- 명령 `x shodan --cfg key=<apikey>` 를 실행하여 액세스 키를 추가합니다.
:::


## 예시

포트 53/dns-udp 및 443/https 에서 IP 주소 8.8.8.8 및 1.1.1.1 의 포트 정보를 조회합니다

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

제공된 호스트 이름 google.com 및 facebook.com 의 IP 주소를 찾습니다

```sh
x shodan dns res google.com facebook.com
```

포트 22 를 사용하는 호스트 정보를 다운로드합니다

```sh
x shodan host download port:22
```

브라우저에서 Shodan 웹사이트를 열고 8.8.8.8:22 관련 정보를 검색합니다

```sh
x shodan open 8.8.8.8:22
```

Shodan을 사용하여 인터넷에서 443 포트와 https 프로토콜을 크롤링합니다

```sh
x shodan scan add --protocol https --port 443
```

브라우저에서 Shodan 웹사이트를 열고 8.8.8.8:22 관련 정보를 검색합니다

```sh
x shodan open 8.8.8.8:22
```

Shodan으로 baidu.com 을 검색하고 facet(차원) "80" 으로 결과를 필터링합니다

```sh
x shodan search --facet 80 baidu.com
```

제공된 호스트 이름 google.com 및 facebook.com 의 IP 주소를 찾습니다

```sh
x shodan dns res google.com facebook.com
```

여러 지리적 위치에서 대상 호스트 8.8.8.8 및 4.4.4.4 로 ping 쿼리

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

여러 지리적 위치에서 대상 호스트 google.com 으로 DNS 쿼리

```sh
x shodan geo dns google.com
```

네트워크 알림의 세부 정보를 확인하는 대화형 UI

```sh
x shodan alert ls
```

터미널 테이블로 데이터를 표시합니다

```sh
x shodan alert trigger ll
```

지정된 트리거를 지정된 &lt;Alert ID&gt; 에 추가합니다. 이 트리거는 대상 호스트 8.8.8.8 의 포트 22를 모니터링합니다.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Shodan을 사용하여 Apple 관련 데이터를 일부 다운로드합니다(기본값은 x_shodan_data.json 파일)

```sh
x shodan download --limit 10 apple
```

다운로드한 데이터에서 포트 정보를 추출하고 결과를 CSV 형식으로 출력합니다

```sh
x shodan host csv -f x_shodan_data.json port
```

미국 상장 기업

```sh
x shodan entitydb ls
```

네트워크 데이터베이스에서 GOOGL Inc. 정보를 검색합니다

```sh
x shodan entitydb search GOOGL
```

검색 조건이 포트 22 일 때 매달 검색 횟수를 조회합니다

```sh
x shodan trend search port:22
```

속성의 상위 값 분포를 얻는 데 사용할 수 있는 패싯 목록을 반환합니다

```sh
x shodan trend facets
```

80 관련 쿼리를 검색합니다

```sh
x shodan query search 80
```

현재 IP 주소 가져오기

```sh
x shodan ip
```

8.8.8.8 ping

```sh
x shodan ping 8.8.8.8
```
## 소개







### Shodan 이란



Shodan 은 검색 엔진이지만, 웹 페이지를 찾는 대신 인터넷에 연결된 기기와 시스템(컴퓨터, 서버, 라우터, 웹캠, 신호등, 스마트 홈 기기 등)을 찾아냅니다. 사물 인터넷의 "Google" 이라 생각할 수 있지만, 웹사이트가 아니라 기기에 초점을 맞춥니다.



Shodan 의 주요 특징은 다음과 같습니다:


- 연결된 기기에 대한 정보를 드러냅니다. Shodan 은 기기의 위치, IP 주소, 운영체제, 열린 포트, 실행 중인 서비스, 심지어 그것을 누가 관리하는지까지 알려줍니다.
- 취약점을 찾는 데 쓸 수 있습니다. 해커는 잘못 설정되었거나 알려진 취약점이 있는 기기를 Shodan 으로 찾아낼 수 있지만, 보안 연구자나 기업도 자신의 시스템에 있는 취약점을 파악하고 고치는 데 활용할 수 있습니다.
- 인터넷에 연결된 흐름에 대한 통찰을 제공합니다. 연구자와 기업은 특정 종류의 기기가 얼마나 인기가 있는지, 어디에 놓여 있는지, 어떻게 쓰이고 있는지를 Shodan 으로 추적할 수 있습니다.



Shodan 은 여러 언어로 된 풍부한 [API](https://developer.shodan.io/api)와 [SDK](https://developer.shodan.io/api/clients)를 제공하므로, 한 걸음 더 나아가 개발하고 활용하기에 좋습니다.



## Python 으로 구현된 공식 Shodan CLI



공식 Shodan CLI 는 Python 으로 구현되어 있으며, [공식 설치 안내](https://help.shodan.io/command-line-interface/0-installation)에 따라 pip 로 설치할 수 있습니다.



x-cmd 도 이 패키지를 제공합니다. `x env use shodan` 또는 `x env try shodan` 만 실행하면 공식 Python 버전인 `shodan` 을 쓸 수 있습니다. x-cmd 가 필요한 Python 환경을 자동으로 준비하고 관리해 주므로, Python 을 따로 설치할 필요가 없습니다.



### 이 모듈의 목표와 장점



이 모듈은 POSIX shell, awk, curl 로 구현한 Shodan CLI 입니다. 가볍고(Python, Node 같은 언어 런타임이 필요 없습니다), 동작이 투명하며, 확장이 쉽습니다.



x-cmd 의 풍부한 모듈/패키지 생태계를 활용해, 이 모듈을 다른 모듈과 연동해 다음을 이뤄내려고 합니다:


- OSV, CVE, CPE, CWE 등 데이터 소스와의 연동
- 더 풍부하고 상호작용적인 Shodan 리포트 생성
- LLM 의 분석 및 자동화 역량을 활용해 사용자가 Shodan 데이터를 더 깊이 이해하도록 돕기
- 그리고 더...

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan alert](/ko/mod/shodan/alert.md) | 알림 관리 |
| [x shodan dns](/ko/mod/shodan/dns.md) | DNS 보기 |
| [x shodan entitydb](/ko/mod/shodan/entitydb.md) | 미국 상장 기업의 정보 조회 |
| [x shodan geo](/ko/mod/shodan/geo.md) | 서로 다른 지리적 위치에 있는 클라우드 서버에서 ping 명령이나 DNS 요청을 보냅니다. |
| [x shodan trend](/ko/mod/shodan/trend.md) | Shodan Trends는 Shodan 기록 결과를 월별로 집계해 제공합니다 |
| [x shodan host](/ko/mod/shodan/host.md) | 도메인 정보 보기 및 검색 |
| [x shodan notifier](/ko/mod/shodan/notifier.md) | 알림자 관리 |
| [x shodan httpheader](/ko/mod/shodan/httpheader.md) | Shodan API 요청 헤더 정보 보기 |
| [x shodan info](/ko/mod/shodan/info.md) | 현재 계정의 API 크레딧 사용 정보 보기 |
| [x shodan internetdb](/ko/mod/shodan/internetdb.md) | Shodan 네트워크 데이터베이스에서 지정한 IP 주소의 정보 조회 |
| [x shodan ip](/ko/mod/shodan/ip.md) | 현재 IP 주소 가져오기 |
| [x shodan ping](/ko/mod/shodan/ping.md) | 여러 지리적 위치에서 대상 호스트에 ping 합니다 |
| [x shodan open](/ko/mod/shodan/open.md) | 브라우저에서 Shodan 웹사이트를 열고 관련 정보를 검색합니다 |
| [x shodan --](/ko/mod/shodan/--.md) | `x shodan host search` 의 줄임말 |
| [x shodan count](/ko/mod/shodan/count.md) | `x shodan host count` 의 줄임말 |
| [x shodan init](/ko/mod/shodan/init.md) | cfg 설정 초기화 |
| [x shodan profile](/ko/mod/shodan/profile.md) | 현재 계정 상태 보기 |
| [x shodan stream](/ko/mod/shodan/stream.md) | TODO |
| [x shodan scan](/ko/mod/shodan/scan.md) | 스캔 관리 |
| [x shodan cve](/ko/mod/shodan/cve.md) | 특정 제품에 취약점이 연결되어 있는지 확인 |
| [x shodan cpe](/ko/mod/shodan/cpe.md) | 지정된 제품을 기준으로 CPE 2.3 사전을 조회합니다 |
| [x shodan query](/ko/mod/shodan/query.md) | 쿼리 검색 |
| [x shodan ddgo](/ko/mod/shodan/ddgo.md) | DuckDuckGo를 사용하여 shodan 공식 웹사이트에서 소프트웨어 관련 정보를 검색합니다 |
| [x shodan ddai](/ko/mod/shodan/ddai.md) | DuckDuckGo와 AI 모듈을 사용하여 shodan 소프트웨어 관련 콘텐츠 목록을 요약합니다 |
| [x shodan cfg](/ko/mod/shodan/cfg.md) | cfg 사용 |
