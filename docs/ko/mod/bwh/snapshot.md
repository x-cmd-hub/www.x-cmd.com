---
url: /ko/mod/bwh/snapshot.md
---
# x bwh snapshot

VPS의 스냅샷을 관리합니다.

## 예시

현재 VPS에서 사용할 수 있는 모든 스냅샷을 나열합니다.

```sh
x bwh snapshot list
```

지정된 설명으로 새 스냅샷을 만듭니다.

```sh
x bwh snapshot create <description>
```

지정된 스냅샷을 삭제합니다.

```sh
x bwh snapshot delete <fileName>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | 스냅샷을 생성한다. |
| [x bwh snapshot list](#x-bwh-snapshot-list) | 스냅샷 목록을 가져온다. |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | 파일 이름으로 스냅샷을 삭제한다. |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | 파일 이름으로 스냅샷을 복원한다. |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | sticky 속성을 설정하거나 해제한다. |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | sticky 속성을 설정하거나 제거할 수 없도록 합니다 |
| [x bwh snapshot export](#x-bwh-snapshot-export) | 스냅샷을 다른 인스턴스로 전송할 수 있는 토큰을 생성한다. |
| [x bwh snapshot import](#x-bwh-snapshot-import) | VEID와 토큰으로 식별되는 다른 인스턴스에서 스냅샷을 가져온다. |


### x bwh snapshot create

스냅샷을 생성한다.


- **사용법**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

스냅샷 목록을 가져온다.


- **사용법**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

파일 이름으로 스냅샷을 삭제한다.


- **사용법**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

파일 이름으로 스냅샷을 복원한다.


- **사용법**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

sticky 속성을 설정하거나 해제한다.


- **사용법**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

sticky 속성을 설정하거나 제거할 수 없도록 합니다


- **사용법**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

스냅샷을 다른 인스턴스로 전송할 수 있는 토큰을 생성한다.


- **사용법**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

VEID와 토큰으로 식별되는 다른 인스턴스에서 스냅샷을 가져온다.


- **사용법**:

```sh
x bwh snapshot import
```