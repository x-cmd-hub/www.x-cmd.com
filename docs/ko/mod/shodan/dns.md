---
url: /ko/mod/shodan/dns.md
---
# x shodan dns

DNS 보기

## 예시

shodan.io의 모든 하위 도메인 및 기타 DNS 레코드 검색

```sh
x shodan dns domain shodan.io
```

8.8.8.8의 IP 주소 목록에 정의된 호스트 이름 찾기

```sh
x shodan dns rev 8.8.8.8
```

제공된 호스트 이름 google.com 및 facebook.com의 IP 주소 찾기

```sh
x shodan dns res google.com facebook.com
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | 지정된 도메인의 모든 하위 도메인 및 기타 DNS 항목을 가져옵니다. 조회당 1개의 쿼리 크레딧을 사용합니다. |
| [x shodan dns resolve](#x-shodan-dns-resolve) | 제공된 호스트 이름 목록의 IP 주소 조회 |
| [x shodan dns reverse](#x-shodan-dns-reverse) | 제공된 IP 주소 목록에 대해 정의된 호스트 이름 조회 |


### x shodan dns domain

지정된 도메인의 모든 하위 도메인 및 기타 DNS 항목을 가져옵니다. 조회당 1개의 쿼리 크레딧을 사용합니다.


- **사용법**:

```sh
x shodan dns domain|d <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 도메인 입력 |


### x shodan dns resolve

제공된 호스트 이름 목록의 IP 주소 조회


- **사용법**:

```sh
x shodan dns resolve|res <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 하나 이상의 호스트 이름 입력 (예: google.com facebook.com) |


### x shodan dns reverse

제공된 IP 주소 목록에 대해 정의된 호스트 이름 조회


- **사용법**:

```sh
x shodan dns reverse|rev <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 하나 이상의 IP 입력 (예: 8.8.8.8 1.1.1.1) |
