---
url: /ko/mod/gl/repo-mr.md
---
# x gl repo mr

저장소 머지 요청 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo mr ls](#x-gl-repo-mr-ls) | 저장소의 머지 요청 목록 보기 |
| [x gl repo mr create](#x-gl-repo-mr-create) | 저장소 머지 요청 만들기 |
| [x gl repo mr edit](#x-gl-repo-mr-edit) | 저장소 머지 요청 편집 |
| [x gl repo mr merge](#x-gl-repo-mr-merge) | 저장소 머지 요청 병합 |
| [x gl repo mr rm](#x-gl-repo-mr-rm) | 저장소 머지 요청 삭제 |
| [x gl repo mr info](#x-gl-repo-mr-info) | 저장소 머지 요청 정보 가져오기 |


### x gl repo mr ls

저장소의 머지 요청 목록 보기


- **사용법**:

```sh
x gl repo mr|pr ls
```

### x gl repo mr create

저장소 머지 요청 만들기


- **예시**:

&lt;owner/repo&gt; 저장소에서 &lt;source_branch&gt; 브랜치에서 &lt;target_branch&gt; 브랜치로 제목이 &lt;title&gt;인 머지 요청 만들기

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **사용법**:

```sh
x gl repo mr|pr create
```

### x gl repo mr edit

저장소 머지 요청 편집


- **예시**:

&lt;owner/repo&gt; 저장소에서 id 16533인 머지 요청의 제목 편집

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **사용법**:

```sh
x gl repo mr|pr edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 머지 요청 ID |


### x gl repo mr merge

저장소 머지 요청 병합


- **예시**:

&lt;owner/repo&gt; 저장소에서 id 16533인 머지 요청 병합

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **사용법**:

```sh
x gl repo mr|pr merge <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 머지 요청 ID |


### x gl repo mr rm

저장소 머지 요청 삭제


- **예시**:

&lt;owner/repo&gt; 저장소에서 id 16533인 머지 요청 삭제

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **사용법**:

```sh
x gl repo mr|pr rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 머지 요청 ID |


### x gl repo mr info

저장소 머지 요청 정보 가져오기


- **예시**:

&lt;owner/repo&gt; 저장소에서 id 16533인 머지 요청 정보 가져오기

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **사용법**:

```sh
x gl repo mr|pr info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 머지 요청 ID |
