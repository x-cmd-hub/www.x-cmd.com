---
url: /ko/mod/gh/repo-file.md
---
# x gh repo file

저장소 협업자 관리

## 예시

저장소 루트 디렉터리 내용 나열

```sh
x gh repo file ls --repo <owner/repo>
```

저장소의 지정 디렉터리 &lt;dir&gt; 내용 나열

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

로컬 파일 &lt;base_file_path&gt; 를 github 저장소 &lt;owner/repo&gt; 기본 브랜치의 &lt;target_file_path&gt; 로 업로드

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | 저장소 디렉터리 내용 나열 |
| [x gh repo file tree](#x-gh-repo-file-tree) | 저장소 디렉터리 트리 나열 |
| [x gh repo file upload](#x-gh-repo-file-upload) | 저장소에 파일 업로드 |
| [x gh repo file download](#x-gh-repo-file-download) | 저장소에서 파일 다운로드 |


### x gh repo file ls

저장소 디렉터리 내용 나열



::: tip
모든 파일을 나열하려면 `x gh repo file tree` 명령을 사용할 수 있습니다
:::


- **사용법**:

```sh
x gh repo file ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 디렉터리 경로. 기본값은 루트 경로입니다 |


### x gh repo file tree

저장소 디렉터리 트리 나열



::: tip
재귀 매개변수를 사용할 때 트리 배열의 제한은 100,000개 항목이며 최대 크기는 7 MB입니다.
:::


- **사용법**:

```sh
x gh repo file tree <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 트리 SHA. 기본값은 저장소 루트 경로입니다 |


### x gh repo file upload

저장소에 파일 업로드


- **예시**:

로컬 파일 &lt;base_file_path&gt; 를 github 저장소 &lt;owner/repo&gt; 기본 브랜치의 &lt;target_file_path&gt; 로 업로드

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **사용법**:

```sh
x gh repo file upload <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 업로드 대상 저장소 경로 |


### x gh repo file download

저장소에서 파일 다운로드


- **사용법**:

```sh
x gh repo file download <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 내 대상 파일 경로 |
| `#2` | 지정된 로컬 파일 경로로 다운로드합니다. (생략 시 현재 디렉터리) |
