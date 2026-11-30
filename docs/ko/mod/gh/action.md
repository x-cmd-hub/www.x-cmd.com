---
url: /ko/mod/gh/action.md
---
# x gh action

GitHub action 관리

## 예시

저장소의 워크플로 나열하기

```sh
x gh action workflow ls --repo <owner/repo>
```

워크플로 실행 요약 나열하기

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

저장소의 워크플로 실행 나열하기

```sh
x gh action run ls --repo <owner/repo>
```

&lt;owner/repo&gt; 저장소 아티팩트에서 &lt;artifact_id&gt; 아티팩트를 로컬 기본 경로로 다운로드

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh action workflow](/ko/mod/gh/action-workflow.md) | 워크플로 관리 |
| [x gh action run](/ko/mod/gh/action-run.md) | 실행 관리 |
| [x gh action artifact](/ko/mod/gh/action-artifact.md) | 아티팩트 관리 |
