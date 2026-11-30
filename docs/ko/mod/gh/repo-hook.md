---
url: /ko/mod/gh/repo-hook.md
---
# x gh repo hook

저장소 웹훅 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | 저장소 웹훅 나열 |
| [x gh repo hook create](#x-gh-repo-hook-create) | 저장소 웹훅 생성 |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | 저장소 웹훅 설정 수정 |
| [x gh repo hook info](#x-gh-repo-hook-info) | 저장소 웹훅 상세 정보 표시 |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | 저장소 웹훅 삭제 |


### x gh repo hook ls

저장소 웹훅 나열


- **사용법**:

```sh
x gh repo hook ls
```

### x gh repo hook create

저장소 웹훅 생성



::: tip
이벤트: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **사용법**:

```sh
x gh repo hook create
```

### x gh repo hook edit

저장소 웹훅 설정 수정



::: tip
이벤트: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **사용법**:

```sh
x gh repo hook edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹훅 ID (`x gh repo hook ls` 로 조회) |


### x gh repo hook info

저장소 웹훅 상세 정보 표시


- **사용법**:

```sh
x gh repo hook info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹훅 ID (`x gh repo hook ls` 로 조회) |


### x gh repo hook rm

저장소 웹훅 삭제


- **사용법**:

```sh
x gh repo hook rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹훅 ID (`x gh repo hook ls` 로 조회) |
