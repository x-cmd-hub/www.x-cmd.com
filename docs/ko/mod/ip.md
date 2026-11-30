---
url: /ko/mod/ip.md
---
# x ip

x ip 는 로컬 IP 주소와 지정된 IP 주소의 지리적 위치를 포함한 IP 주소 정보를 조회하는 데 사용됩니다

## 예시

이 컴퓨터의 모든 IP 주소 나열

```sh
x ip
```

현재 IP 주소의 지리적 위치를 가져오기

```sh
x ip geolite
```

IP 주소 8.8.8.8의 지리적 위치를 가져오기

```sh
x ip geolite 8.8.8.8
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ip geolite](/ko/mod/ip/geolite.md) | ipinfo.io 웹사이트를 사용하여 IP 주소의 지리적 위치를 가져오기 |
| [x ip ls](/ko/mod/ip/ls.md) | 이 컴퓨터의 모든 IP 주소 나열 |
| [x ip info](/ko/mod/ip/info.md) | IP 주소의 분류 속성을 표시합니다. |
| [x ip c](/ko/mod/ip/c.md) | ifconfig(linux), ipconfig(windows)를 사용하여 정보를 표시합니다. |
| [x ip a](/ko/mod/ip/a.md) | 'ip addr'를 사용하여 정보를 표시합니다 |
| [x ip cidr](/ko/mod/ip/cidr.md) | CIDR 관련 정보 표시 |
| [x ip iter](/ko/mod/ip/iter.md) | 서브넷의 모든 IP 순회 |
| [x ip map](/ko/mod/ip/map.md) | ICMP 핑과 tcping을 사용하여 IP 주소 검색(포트 22, 80이 기본값) |
| [x ip tps](/ko/mod/ip/tps.md) | tcp 요청을 병렬로 사용하여 포트 검색 |
