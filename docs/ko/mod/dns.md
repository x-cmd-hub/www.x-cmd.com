---
url: /ko/mod/dns.md
---
# x dns

DNS(도메인 이름 시스템) 설정 관리 유틸리티.

현재 DNS 설정 확인, 사용 가능한 DNS 서버 목록 표시,

그리고 시스템의 DNS 캐시 새로 고침.

## 예시

현재 DNS 구성을 표시한다

```sh
x dns
```

현재 DNS 설정을 자세히 확인한다

```sh
x dns current
```

사용 가능한 모든 DNS 서버를 나열한다

```sh
x dns ls
```

DNS 서버를 JSON 형식으로 나열한다

```sh
x dns ls --json
```

목록을 파이프로 넘긴다 (stdout이 TTY가 아닐 때 자동으로 TSV로 대체)

```sh
x dns ls | cat
```

시스템의 DNS 캐시를 새로 고친다

```sh
x dns refresh
```

DNS 구성을 다시 불러온다 (변경 없이 구성을 다시 읽음)

```sh
x dns reload
```

시스템 전체 DNS를 설정한다 (기본 동작. scutil / 모든 인터페이스 / Linux 는 3단계 폴백)

```sh
x dns set 8.8.8.8 1.1.1.1
```

특정 service / connection / interface 에 DNS를 설정한다

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

/etc/resolv.conf 에 직접 기록한다 (Linux 전용. 컨테이너, chroot 환경)

```sh
x dns set --file 8.8.8.8
```

실행하지 않고 명령을 미리 본다

```sh
x dns set --dry-run 8.8.8.8
```

시스템 전체 DNS를 DHCP로 되돌린다

```sh
x dns reset
```

특정 service / connection / interface 를 DHCP로 되돌린다

```sh
x dns reset Wi-Fi
```

현재 DNS 상태를 'home-router' 로 저장한다

```sh
x dns backup home-router
```

'home-router' 백업에서 DNS를 복원한다

```sh
x dns restore home-router
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x dns current](/ko/mod/dns/current.md) | 현재 DNS 구성 정보를 확인한다 |
| [x dns ls](/ko/mod/dns/ls.md) | 사용 가능한 DNS 서버 주소를 나열한다 |
| [x dns refresh](/ko/mod/dns/refresh.md) | DNS 응답 캐시를 비운다 |
| [x dns reload](/ko/mod/dns/reload.md) | DNS 구성을 다시 불러온다 (서비스가 구성을 다시 읽게 한다) |
| [x dns set](/ko/mod/dns/set.md) | DNS 서버를 설정한다 (기본적으로는 시스템 전체, 대상을 지정하면 해당 대상에 적용) |
| [x dns reset](/ko/mod/dns/reset.md) | DNS를 자동 / DHCP 기본값으로 되돌린다 (기본적으로는 시스템 전체, 대상을 지정하면 해당 대상에 적용) |
| [x dns backup](/ko/mod/dns/backup.md) | 현재 DNS 상태를 이름이 지정된 백업으로 저장한다 |
| [x dns restore](/ko/mod/dns/restore.md) | 이전 백업에서 DNS를 복원한다 |
