---
url: /ko/mod/gt/repo-release.md
---
# x gt repo release

저장소 릴리스 관리

## 예시

x-cmd/x-cmd 저장소의 모든 릴리스 버전 목록

```sh
x gt repo release ls -r x-cmd/x-cmd
```

x-cmd/x-cmd 의 main 브랜치에 설명 '# v1.1.0' 으로 v1.1.0 릴리스 생성

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

파일을 x-cmd/x-cmd 저장소 릴리스에 첨부 파일로 업로드

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

x-cmd/x-cmd 저장소 릴리스의 모든 첨부 파일 목록

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | 저장소 릴리스 나열 |
| [x gt repo release create](#x-gt-repo-release-create) | 저장소 릴리스 생성 |
| [x gt repo release info](#x-gt-repo-release-info) | 저장소의 상세 정보 표시 |
| [x gt repo release edit](#x-gt-repo-release-edit) | 릴리스 정보 업데이트 |
| [x gt repo release rm](#x-gt-repo-release-rm) | 저장소 릴리스 삭제 |
| [x gt repo release latest](#x-gt-repo-release-latest) | 최신 릴리스 표시 |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | 저장소 릴리스 첨부 파일 관리 |


### x gt repo release ls

저장소 릴리스 나열


- **예시**:

x-cmd/x-cmd 저장소의 모든 릴리스 버전 나열

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **사용법**:

```sh
x gt repo release ls
```

### x gt repo release create

저장소 릴리스 생성


- **예시**:

x-cmd/x-cmd 저장소의 main 브랜치에 이름이 v1.1.0이고 설명이 '# v1.1.0'인 릴리스 생성

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **사용법**:

```sh
x gt repo release create
```

### x gt repo release info

저장소의 상세 정보 표시


- **예시**:

x-cmd/x-cmd 저장소에서 ID가 &lt;release_id&gt;인 릴리스의 정보 표시

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **사용법**:

```sh
x gt repo release info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID (`x gt repo release ls` 로 확인) |


### x gt repo release edit

릴리스 정보 업데이트


- **예시**:

ID가 &lt;release_id&gt;인 릴리스를 프리릴리스 버전으로 편집

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **사용법**:

```sh
x gt repo release edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID (`x gt repo release ls` 로 확인) |


### x gt repo release rm

저장소 릴리스 삭제


- **예시**:

x-cmd/x-cmd 저장소에서 ID가 &lt;release_id&gt;인 릴리스 삭제

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **사용법**:

```sh
x gt repo release rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID (`x gt repo release ls` 로 확인) |


### x gt repo release latest

최신 릴리스 표시


- **예시**:

x-cmd/x-cmd의 최신 릴리스 표시

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **사용법**:

```sh
x gt repo release latest
```

### x gt repo release attachment

저장소 릴리스 첨부 파일 관리


- **예시**:

&lt;file_path&gt; 를 x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 의 첨부 파일로 업로드

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 의 모든 첨부 파일 나열

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 에서 첨부 파일 &lt;attachment_id&gt; 삭제

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | 릴리스 첨부 파일 나열 |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | 릴리스 첨부 파일 정보 가져오기 |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | 릴리스 첨부 파일로 업로드 |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | 릴리스 첨부 파일 다운로드 |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | 릴리스 첨부 파일 삭제 |


### x gt repo release attachment ls

릴리스 첨부 파일 나열


- **예시**:

x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 의 모든 첨부 파일 나열

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

릴리스 &lt;release_id&gt; 의 첨부 파일 목록을 원본 JSON으로 출력

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **사용법**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

릴리스 첨부 파일 정보 가져오기


- **예시**:

x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 의 첨부 파일 &lt;attachment_id&gt; 정보 표시

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **사용법**:

```sh
x gt repo release attachment|asset info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 첨부 파일 ID (`x gt repo release attachment ls` 로 확인) |


### x gt repo release attachment upload

릴리스 첨부 파일로 업로드



::: tip
&lt;file_path&gt; 로 `-` 를 전달하면 표준 입력에서 파일을 읽습니다. 첨부 파일 이름은 기본적으로 경로 인자의 파일명입니다.
:::


- **예시**:

&lt;file_path&gt; 를 x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 의 첨부 파일로 업로드

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **사용법**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 업로드할 첨부 파일 경로. 표준 입력에서 읽으려면 `-` 사용 |


### x gt repo release attachment download

릴리스 첨부 파일 다운로드


- **예시**:

x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 에서 첨부 파일 &lt;attachment_id&gt; 를 현재 디렉터리로 다운로드

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 에서 첨부 파일 &lt;attachment_id&gt; 를 ./dist 디렉터리로 다운로드

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **사용법**:

```sh
x gt repo release attachment|asset download <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 첨부 파일 ID (`x gt repo release attachment ls` 로 확인) |


### x gt repo release attachment rm

릴리스 첨부 파일 삭제


- **예시**:

x-cmd/x-cmd 저장소 릴리스 &lt;release_id&gt; 에서 첨부 파일 &lt;attachment_id&gt; 삭제

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **사용법**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 첨부 파일 ID (`x gt repo release attachment ls` 로 확인) |
