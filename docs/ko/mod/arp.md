---
url: /ko/mod/arp.md
---
# x arp

이 모듈은 로컬 시스템의 ARP 캐시 테이블을 표시하는 데 사용되며 CSV, TSV, TUI 애플리케이션 세 가지 출력 형식을 지원합니다.

TSV/CSV의 헤더 정보는 다음과 같습니다: ip, mac, if, suspicious, scope, type

## 예시

이는 'x arp --auto'와 같습니다. 이 모드에서 표준 출력이 터미널(tty)에 연결되어 있으면 대화형 모드가 시작되고, 그렇지 않으면 TSV 형식으로 출력됩니다.

```sh
x arp
```

불완전한 상태의 항목을 포함한 모든 ARP 테이블 표시

```sh
x arp --all
```

MAC 주소와 연결된 제조사 또는 조직 정보를 표시하지 않음

```sh
x arp --no-vendor
```

ARP 캐시 테이블을 csv 형식으로 보기

```sh
x arp --csv
```

ARP 캐시 테이블을 tsv 형식으로 보기

```sh
x arp --tsv
```

tui 앱으로 ARP 캐시 테이블 확인

```sh
x arp --app
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x arp ls](/ko/mod/arp/ls.md) | ARP 테이블 검색 |
