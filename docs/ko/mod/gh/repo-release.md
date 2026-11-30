---
url: /ko/mod/gh/repo-release.md
---
# x gh repo release

저장소 릴리스 관리

## 예시

x-cmd/x-cmd 저장소의 모든 발행 버전 나열

```sh
x gh repo release ls -r x-cmd/x-cmd
```

v0.0.1 태그의 릴리스 생성

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

파일 &lt;file_path&gt; 를 &lt;owner/repo&gt; 저장소의 릴리스 &lt;releaese_id&gt; 첨부 파일로 업로드

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | 저장소 릴리스 목록 보기 |
| [x gh repo release create](#x-gh-repo-release-create) | 저장소 릴리스 만들기 |
| [x gh repo release edit](#x-gh-repo-release-edit) | 릴리스 정보 업데이트 |
| [x gh repo release info](#x-gh-repo-release-info) | 릴리스의 자세한 정보 표시 |
| [x gh repo release latest](#x-gh-repo-release-latest) | 최신 릴리스 표시 |
| [x gh repo release rm](#x-gh-repo-release-rm) | 저장소 릴리스 삭제 |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | 릴리스 첨부 파일 관리 |


### x gh repo release ls

저장소 릴리스 목록 보기


- **예시**:

x-cmd/x-cmd 저장소의 모든 릴리스 버전 보기

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **사용법**:

```sh
x gh repo release ls
```

### x gh repo release create

저장소 릴리스 만들기


- **예시**:

v0.0.1 태그에 대한 릴리스 만들기

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

x-cmd/x-cmd 저장소의 main 브랜치에 이름이 v1.1.0이고 설명이 '# v1.1.0'인 릴리스 만들기

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **사용법**:

```sh
x gh repo release create
```

### x gh repo release edit

릴리스 정보 업데이트


- **예시**:

ID가 &lt;release_id&gt;인 릴리스를 프리릴리스 버전으로 편집

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **사용법**:

```sh
x gh repo release edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID (`x gh repo release ls` 로 조회) |


### x gh repo release info

릴리스의 자세한 정보 표시


- **예시**:

x-cmd/x-cmd 저장소에서 ID가 &lt;release_id&gt;인 릴리스의 정보 표시

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **사용법**:

```sh
x gh repo release info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID (`x gh repo release ls` 로 획득) |


### x gh repo release latest

최신 릴리스 표시


- **예시**:

x-cmd/x-cmd 의 최신 릴리스 표시

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **사용법**:

```sh
x gh repo release latest
```

### x gh repo release rm

저장소 릴리스 삭제


- **예시**:

x-cmd/x-cmd 저장소에서 ID가 &lt;release_id&gt;인 릴리스 삭제

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **사용법**:

```sh
x gh repo release rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID (`x gh repo release ls` 로 획득) |


### x gh repo release attachment

릴리스 첨부 파일 관리


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;releaese_id&gt;인 릴리스의 모든 첨부 리소스 보기

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

&lt;owner/repo&gt; 저장소에서 &lt;releaese_id&gt; 릴리스의 첨부 파일로 &lt;file_path&gt; 업로드

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

&lt;owner/repo&gt; 저장소에서 ID가 &lt;release_id&gt;인 릴리스의 모든 첨부 파일 다운로드

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | 릴리스 첨부 파일 목록 보기 |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | 릴리스 첨부 파일 정보 가져오기 |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | 릴리스 첨부 파일 업로드 |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | 릴리스 첨부 파일 정보 편집 |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | 릴리스 첨부 파일 삭제 |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | 지정된 릴리스 첨부 파일 다운로드 |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | 지정된 릴리스의 모든 첨부 파일 다운로드 |


### x gh repo release attachment ls

릴리스 첨부 파일 목록 보기


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;releaese_id&gt;인 릴리스의 모든 첨부 리소스 보기

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **사용법**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

릴리스 첨부 파일 정보 가져오기


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;attachment_id&gt;인 첨부 리소스의 정보 표시

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **사용법**:

```sh
x gh repo release attachment|asset info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첨부 파일 ID (`x gh repo release attachment ls` 로 획득) |


### x gh repo release attachment upload

릴리스 첨부 파일 업로드


- **예시**:

&lt;owner/repo&gt; 저장소에서 &lt;releaese_id&gt; 릴리스의 첨부 파일로 &lt;file_path&gt; 업로드

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **사용법**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 업로드할 첨부 파일 경로, stdin '-' |


### x gh repo release attachment edit

릴리스 첨부 파일 정보 편집


- **예시**:

&lt;owner/repo&gt; 저장소의 첨부 파일 이름 바꾸기

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **사용법**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첨부 파일 ID (`x gh repo release attachment ls` 로 조회) |


### x gh repo release attachment rm

릴리스 첨부 파일 삭제


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;attachment_id&gt;인 첨부 리소스 삭제

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **사용법**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첨부 파일 ID (`x gh repo release attachment ls` 로 획득) |


### x gh repo release attachment download

지정된 릴리스 첨부 파일 다운로드


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;attachment_id&gt;인 첨부 리소스 다운로드

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **사용법**:

```sh
x gh repo release attachment|asset download <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첨부 파일 ID (`x gh repo release attachment ls` 로 획득) |


### x gh repo release attachment downloadall

지정된 릴리스의 모든 첨부 파일 다운로드


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;release_id&gt;인 릴리스의 모든 첨부 파일 다운로드

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **사용법**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID |
