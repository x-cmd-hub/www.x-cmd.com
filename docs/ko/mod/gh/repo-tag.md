---
url: /ko/mod/gh/repo-tag.md
---
# x gh repo tag

저장소 태그 관리

## 예시

원격 저장소 &lt;owner/repo&gt; 의 &lt;commit_sha&gt; 에 v0.0.1 태그 생성

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | 저장소 태그 목록 나열 |
| [x gh repo tag info](#x-gh-repo-tag-info) | 태그 상세 정보 표시 |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | 태그 참조 정보 표시 |
| [x gh repo tag create](#x-gh-repo-tag-create) | 저장소 태그 생성 |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | 저장소 태그 삭제 |


### x gh repo tag ls

저장소 태그 목록 나열


- **사용법**:

```sh
x gh repo tag ls
```

### x gh repo tag info

태그 상세 정보 표시


- **사용법**:

```sh
x gh repo tag info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 태그 이름 (예: (v0.0.1)) 또는 .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

태그 참조 정보 표시


- **사용법**:

```sh
x gh repo tag ref <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 태그 이름 (예: (v0.0.1)) |


### x gh repo tag create

저장소 태그 생성



::: tip
`--object`는 보통 지정된 브랜치의 최신 커밋으로 생성되며, 브랜치의 &lt;commit_sha&gt; 는 `x gh repo branch ...` 로 확인할 수 있습니다
:::


- **예시**:

원격 저장소 &lt;owner/repo&gt; 의 &lt;commit_sha&gt; 를 기준으로 v0.0.1 태그 생성

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **사용법**:

```sh
x gh repo tag create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 태그 이름 (예: (v0.0.1)) |


### x gh repo tag rm

저장소 태그 삭제


- **사용법**:

```sh
x gh repo tag rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 태그 이름 (예: (v0.0.1)) |
