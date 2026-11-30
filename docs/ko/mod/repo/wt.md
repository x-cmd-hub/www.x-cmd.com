---
url: /ko/mod/repo/wt.md
---
# x repo wt

worktree 관리: 만들기 또는 붙이기(기본값), 명시적으로 create, 나열(ls), 제거(rm). worktree 만 다루는 얇은 래퍼로 fetch 도 merge 도 하지 않습니다

## 예시

기본: feat/auth 에서 만들거나 붙입니다 (브랜치가 없으면 HEAD 에서 새로 만들고, 있으면 붙입니다)

```sh
x repo wt x-bash/repo feat/auth
```

worktree 나열: bare + 기본 wt + 추가분

```sh
x repo wt ls x-bash/repo
```

git worktree remove 를 통한 안전한 삭제. rm -rf 를 직접 사용하지 마세요

```sh
x repo wt rm x-bash/repo feat/auth
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | &lt;branch&gt; 에 &lt;id&gt; 의 worktree 를 만듭니다 (명시적 형태). 기본값 x repo wt &lt;id&gt; &lt;branch&gt; 와 동일합니다 |
| [x repo wt ls](#x-repo-wt-ls) | &lt;id&gt; 의 모든 worktree 나열 (bare + 기본 wt + 추가분. bare 자체는 git worktree list 에 나타나지 않습니다) |
| [x repo wt rm](#x-repo-wt-rm) | &lt;id&gt; 의 &lt;branch&gt; worktree 를 안전하게 삭제합니다. git worktree remove 를 사용하고 bare 의 worktrees/ 레지스트리도 동기화됩니다. rm -rf 를 직접 사용하지 마세요 |


### x repo wt create

&lt;branch&gt; 에 &lt;id&gt; 의 worktree 를 만듭니다 (명시적 형태). 기본값 x repo wt &lt;id&gt; &lt;branch&gt; 와 동일합니다


- **사용법**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 id. / 로 시작하는 fuzzy 쿼리를 받습니다 |
| `#2` | worktree 를 만들거나 붙일 브랜치. 없으면 HEAD 에서 새로 만들고, 있으면 붙입니다 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-h` | create 도움말 보기 |


### x repo wt ls

&lt;id&gt; 의 모든 worktree 나열 (bare + 기본 wt + 추가분. bare 자체는 git worktree list 에 나타나지 않습니다)


- **사용법**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 id. / 로 시작하는 fuzzy 쿼리를 받습니다 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-h` | ls 도움말 보기 |


### x repo wt rm

&lt;id&gt; 의 &lt;branch&gt; worktree 를 안전하게 삭제합니다. git worktree remove 를 사용하고 bare 의 worktrees/ 레지스트리도 동기화됩니다. rm -rf 를 직접 사용하지 마세요


- **사용법**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 id. / 로 시작하는 fuzzy 쿼리를 받습니다 |
| `#2` | 삭제할 worktree 의 브랜치 이름. 이미 붙여진 worktree 와 일치해야 하며, 그렇지 않으면 git 이 오류를 냅니다 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-h` | rm 도움말 보기 |
