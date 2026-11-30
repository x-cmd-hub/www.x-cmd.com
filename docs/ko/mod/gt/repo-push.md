---
url: /ko/mod/gt/repo-push.md
---
# x gt repo push

저장소 푸시 규칙 관리

## 예시

메일 접미사가 '@x-cmd.com'인 경우만 허용하는 push 규칙을 설정하고 활성화합니다

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | 저장소 푸시 규칙 설정 |
| [x gt repo push info](#x-gt-repo-push-info) | 저장소 푸시 규칙 정보 가져오기 |


### x gt repo push set

저장소 푸시 규칙 설정


- **예시**:

메일 접미사가 '@x-cmd.com'인 경우만 허용하는 push 규칙을 설정하고 활성화합니다

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **사용법**:

```sh
x gt repo push set [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--author_email_suffix` &lt;email_suffix&gt; | 푸시 이메일 접미사 설정 |
| `--commit_message_regex` &lt;regex&gt; | 커밋 메시지 정규식 설정 |
| `--max_file_size` &lt;size&gt; | 단일 파일 크기 제한(MB, &lt;=100MB) |
| `--restrict_push_own_commit` | 소유자 이메일로만 본인의 커밋 푸시 |
| `--restrict_author_email_suffix` | 지정된 이메일 접미사 푸시만 켜기 |
| `--restrict_commit_message` | 커밋 메시지 정규식 검사 켜기 |
| `--restrict_file_size` | 단일 파일 크기 검사 켜기 |
| `--except_manager` | 저장소 관리자가 모든 검사를 무시하도록 켜기 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo push info

저장소 푸시 규칙 정보 가져오기


- **사용법**:

```sh
x gt repo push info [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
