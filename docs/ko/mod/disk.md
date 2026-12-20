---
url: /ko/mod/disk.md
---
# x disk

디스크 도구: 기기 관리 및 마운트/언마운트, 플랫폼 공통 출력, TTY 색상 출력과 --tsv 기계 판독 출력


::: tip 디바이스 관리 및 마운트/마운트 해제 작업을 지원하는 디스크 도구
TTY 색상 출력과 stat용 --tsv 출력을 지원하는 크로스 플랫폼.
:::


## 예시

예제: 디스크 전체 개요 표시 (info + stat 테이블)

```sh
x disk
```

예제: 디스크 하드웨어 정보만 표시

```sh
x disk info
```

예제: 디스크 기본 정보 표시

```sh
x disk info --simple
```

예제: 캐시 강제 새로고침 후 디스크 정보 다시 가져오기

```sh
x disk info --fresh
```

예제: 파일 시스템 사용량 테이블 표시

```sh
x disk stat
```

예제: TSV 출력 (스크립트 친화적)

```sh
x disk stat --tsv
```

예제: 디스크 및 파티션 목록 표시

```sh
x disk ls
```

예제: 모든 제거 가능한 디스크 꺼내기

```sh
x disk eject
```

예제: 특정 디스크 디바이스 꺼내기

```sh
x disk eject /dev/disk3
```

예제: 디바이스를 마운트 포인트에 마운트

```sh
x disk mount /dev/sdb1 /mnt/usb
```

예제: 옵션과 함께 디바이스 마운트

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

예제: 마운트된 파일 시스템 마운트 해제

```sh
x disk umount /mnt/usb
```

예제: 지연 마운트 해제 (사용 중에도 동작)

```sh
x disk umount --lazy /mnt/usb
```

예제: 읽기 전용으로 다시 마운트

```sh
x disk remount /mnt/usb ro
```

예제: 읽기-쓰기로 다시 마운트

```sh
x disk remount /mnt/usb rw
```

예제: 사용 가능한 모든 디바이스 및 마운트 상태 표시

```sh
x disk device ls
```

예제: 디바이스 상세 정보 표시

```sh
x disk device info /dev/sdb
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x disk sum](/ko/mod/disk/sum.md) | 물리 디스크 하드웨어 정보를 표시한 다음 파일 시스템 사용량 테이블을 표시합니다 (인수 없이 "x disk" 실행과 동일) |
| [x disk info](/ko/mod/disk/info.md) | 디스크/볼륨의 정적 하드웨어 정보만 표시합니다 — 사용량 통계는 포함되지 않습니다. |
| [x disk stat](/ko/mod/disk/stat.md) | 파일 시스템 사용량을 물리 디스크별로 그룹화하여 간결한 테이블 형식으로 표시합니다. |
| [x disk ls](/ko/mod/disk/ls.md) | 디스크와 파티션의 간결한 테이블 목록을 표시합니다. |
| [x disk eject](/ko/mod/disk/eject.md) | 제거 가능한 미디어(USB 드라이브, 광학 디스크 등)를 꺼냅니다. |
| [x disk mount](/ko/mod/disk/mount.md) | 디바이스를 마운트 포인트 디렉터리에 마운트합니다. |
| [x disk umount](/ko/mod/disk/umount.md) | 마운트된 파일 시스템을 마운트 해제합니다. |
| [x disk remount](/ko/mod/disk/remount.md) | 파일 시스템을 다른 옵션으로 다시 마운트합니다. |
| [x disk device](/ko/mod/disk/device.md) | 사용 가능한 블록 디바이스를 나열하거나 검사합니다. |
