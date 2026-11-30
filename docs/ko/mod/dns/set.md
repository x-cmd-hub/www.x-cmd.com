---
url: /ko/mod/dns/set.md
---
# x dns set

DNS 서버를 설정한다 (기본적으로는 시스템 전체, 대상을 지정하면 해당 대상에 적용)


::: tip 대상 없음: 시스템 전체.
macOS -&gt; scutil; Windows -&gt; 모든 물리적 어댑터;

  Linux -&gt; 3단계 폴백: NetworkManager -&gt; systemd-resolved -&gt; /etc/resolv.conf.

대상 있음: 대상별로 적용.

  macOS -&gt; networksetup; Linux -&gt; nmcli;

  Windows -&gt; Set-DnsClientServerAddress.

IPv4 / IPv6 자동 감지. root 권한(sudo)이 필요합니다.
:::


## 사용법

```sh
x dns set [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file` | /etc/resolv.conf 에 직접 기록한다 (Linux 전용, NetworkManager 우회) |
| `--dry-run` | 실행될 명령을 표시만 하고 실행하지 않는다 |
| `--no-ipv4` | IPv4 서버를 건너뛴다 |
| `--no-ipv6` | IPv6 서버를 건너뛴다 |
