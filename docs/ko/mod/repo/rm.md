---
url: /ko/mod/repo/rm.md
---
# x repo rm

저장소를 삭제합니다: 먼저 git worktree remove 로 모든 worktree 를 삭제한 뒤 bare 를 삭제합니다(위험 — bare 가 커밋의 유일한 사본을 보관합니다)

## 사용법

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-h` | rm 도움말 보기 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | 저장소 id (예: x-bash/repo) |


### x repo rm id

저장소 id (예: x-bash/repo)


- **사용법**:

```sh
x repo rm id
```