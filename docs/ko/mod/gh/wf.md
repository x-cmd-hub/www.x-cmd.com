---
url: /ko/mod/gh/wf.md
---
# x gh wf

`x gh action workflow` 의 축약 별칭

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh wf ls](#x-gh-wf-ls) | 워크플로 정보를 대화형으로 표시 |
| [x gh wf ll](#x-gh-wf-ll) | 저장소의 워크플로 목록 보기 |
| [x gh wf view](#x-gh-wf-view) | 워크플로 실행 요약 목록 보기 |
| [x gh wf run](#x-gh-wf-run) | workflow_dispatch 이벤트를 생성하여 워크플로 실행 |
| [x gh wf disable](#x-gh-wf-disable) | 워크플로 비활성화 |
| [x gh wf enable](#x-gh-wf-enable) | 워크플로 활성화 |


### x gh wf ls

워크플로 정보를 대화형으로 표시


- **사용법**:

```sh
x gh wf ls
```

### x gh wf ll

저장소의 워크플로 목록 보기


- **사용법**:

```sh
x gh wf ll
```

### x gh wf view

워크플로 실행 요약 목록 보기


- **사용법**:

```sh
x gh wf view|v <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 워크플로 ID (`x gh action workflow ls` 로 획득) |


### x gh wf run

workflow_dispatch 이벤트를 생성하여 워크플로 실행


- **예시**:

workflow_dispatch 이벤트를 생성하여 &lt;workflow 이름이 Lint&gt; 인 워크플로를 실행

```sh
x gh action workflow run --repo <owner/repo> Lint
```

&lt;원격 파일 .github/workflows/lint.yml&gt; 의 workflow_dispatch 이벤트를 실행하고 키-값 파라미터를 사용

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

workflow_dispatch 이벤트를 실행하고 표준 입력에서 키-값 파라미터를 사용

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **사용법**:

```sh
x gh wf run|dispatch <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 워크플로 &lt;name&gt; 또는 &lt;relative_file_path&gt; 또는 .id=&lt;workflow_id&gt; |


### x gh wf disable

워크플로 비활성화


- **사용법**:

```sh
x gh wf disable <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 워크플로 ID (`x gh action workflow ls` 로 획득) |


### x gh wf enable

워크플로 활성화


- **사용법**:

```sh
x gh wf enable <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 워크플로 ID (`x gh action workflow ls` 로 획득) |
