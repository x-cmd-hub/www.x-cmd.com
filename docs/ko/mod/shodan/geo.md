---
url: /ko/mod/shodan/geo.md
---
# x shodan geo

서로 다른 지리적 위치에 있는 클라우드 서버에서 ping 명령이나 DNS 요청을 보냅니다.

## 예시

여러 지리적 위치에서 대상 호스트 8.8.8.8 로의 ping 조회

```sh
x shodan geo ping 8.8.8.8
```

여러 지리적 위치에서 대상 호스트 8.8.8.8 로의 ping 조회

```sh
x shodan geo geoping 8.8.8.8
```

여러 지리적 위치에서 대상 호스트 google.com 로의 DNS 조회

```sh
x shodan geo dns google.com
```

클라우드에서 대상 호스트 google.com 로의 DNS 조회

```sh
x shodan geo dns1 google.com
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | 여러 지리적 위치에서 대상 호스트에 ping (이 API는 아마 작동하지 않을 것입니다) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | 여러 지리적 위치에서 대상 호스트에 ping |
| [x shodan geo dns](#x-shodan-geo-dns) | 클라우드에서 대상 호스트에 대한 DNS 조회 실행 |
| [x shodan geo dns1](#x-shodan-geo-dns1) | 여러 지리적 위치에서 대상 호스트에 대한 DNS 조회 실행 |


### x shodan geo ping

여러 지리적 위치에서 대상 호스트에 ping (이 API는 아마 작동하지 않을 것입니다)


- **사용법**:

```sh
x shodan geo ping <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

여러 지리적 위치에서 대상 호스트에 ping


- **사용법**:

```sh
x shodan geo geoping <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

클라우드에서 대상 호스트에 대한 DNS 조회 실행


- **사용법**:

```sh
x shodan geo dns <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 도메인 |


### x shodan geo dns1

여러 지리적 위치에서 대상 호스트에 대한 DNS 조회 실행


- **사용법**:

```sh
x shodan geo dns1 <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 도메인 |
