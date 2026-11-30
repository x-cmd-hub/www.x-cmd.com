---
url: /ko/mod/bwh/backup.md
---
# x bwh backup

VPS의 백업을 관리합니다.

## 예시

현재 VPS에서 사용할 수 있는 모든 백업을 나열합니다.

```sh
x bwh backup list
```

`<backupToken>`으로 식별되는 백업을 스냅샷으로 복사합니다.

```sh
x bwh backup copytosnapshot <backupToken>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | 자동 백업 목록을 가져옵니다. |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | Backuptoken으로 식별되는 백업을 복원 가능한 스냅샷으로 복사합니다. |


### x bwh backup list

자동 백업 목록을 가져옵니다.


- **사용법**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

Backuptoken으로 식별되는 백업을 복원 가능한 스냅샷으로 복사합니다.


- **사용법**:

```sh
x bwh backup copytosnapshot
```