---
url: /ko/mod/root/repoint.md
---
# x root repoint

x-cmd 루트 디렉터리(`___X_CMD_ROOT`)가 실제로 가리키는 곳을 관리한다 — 루트 인스턴스 폴더를 다른 위치로 옮기고 원래 위치에는 심볼릭 링크를 남긴다

## 예시

x-cmd 루트 디렉터리가 가리키는 실제 경로 표시

```sh
x root repoint
```

루트 인스턴스 폴더를 ~/disk2/x-cmd-root 로 옮긴다. 원래의 ___X_CMD_ROOT 경로는 그것을 가리키는 심볼릭 링크로 남는다

```sh
x root repoint apply ~/disk2/x-cmd-root
```

repoint를 되돌려 루트 인스턴스 폴더를 기본 경로로 되돌린다

```sh
x root repoint revoke
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | x-cmd 루트 디렉터리가 가리키는 실제 경로를 표시한다(심볼릭 링크를 확인한 후의 실제 경로) |
| [x root repoint apply](#x-root-repoint-apply) | x-cmd 루트 인스턴스 폴더를 대상 경로로 옮기고 `___X_CMD_ROOT` 가 심볼릭 링크를 통해 그곳을 가리키도록 한다(대상 경로는 존재하지 않아야 한다) |
| [x root repoint revoke](#x-root-repoint-revoke) | repoint를 되돌린다 — 루트 인스턴스 폴더를 `___X_CMD_ROOT` 기본 경로로 되돌리고 심볼릭 링크를 제거한다 |


### x root repoint current

x-cmd 루트 디렉터리가 가리키는 실제 경로를 표시한다(심볼릭 링크를 확인한 후의 실제 경로)


- **사용법**:

```sh
x root repoint current
```

### x root repoint apply

x-cmd 루트 인스턴스 폴더를 대상 경로로 옮기고 `___X_CMD_ROOT` 가 심볼릭 링크를 통해 그곳을 가리키도록 한다(대상 경로는 존재하지 않아야 한다)


- **예시**:

대상 폴더 경로(존재하지 않아야 하며, 이동 중 자동으로 생성됨)

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **사용법**:

```sh
x root repoint apply <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 루트 인스턴스 폴더를 ~/disk2/x-cmd-root 로 옮긴다. `___X_CMD_ROOT` 가 그것을 가리키는 심볼릭 링크가 된다 |


### x root repoint revoke

repoint를 되돌린다 — 루트 인스턴스 폴더를 `___X_CMD_ROOT` 기본 경로로 되돌리고 심볼릭 링크를 제거한다


- **예시**:

기본 경로로 되돌려 `___X_CMD_ROOT` 를 실제 폴더로 복원한다

```sh
x root repoint revoke
```

- **사용법**:

```sh
x root repoint revoke
```