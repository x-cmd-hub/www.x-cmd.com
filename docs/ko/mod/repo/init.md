---
url: /ko/mod/repo/init.md
---
# x repo init

빈 bare 저장소를 uninitialized 에서 initialized 상태로 전환합니다. 최소 README 를 생성하고 커밋해 main 으로 push 한 뒤 기본 worktree 를 붙입니다

## 사용법

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-h` | init 도움말 보기 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | 저장소 id (예: x-bash/repo); bare 가 없으면 먼저 clone 합니다 |


### x repo init id

저장소 id (예: x-bash/repo); bare 가 없으면 먼저 clone 합니다


- **사용법**:

```sh
x repo init id
```