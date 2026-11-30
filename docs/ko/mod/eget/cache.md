---
url: /ko/mod/eget/cache.md
---
# x eget cache

eget 캐시를 통합 관리한다(원본 아카이브 + 추출된 snap 바이너리)


::: tip eget 은 두 개의 캐시를 유지한다:
- `cache/<owner>--<repo>/<version>/<asset>` — 다운로드한 원본 아카이브로 SHA-256 검증됨.
  - `snap/<owner>--<repo>/<version>/bin/<binary>` — 추출되어 바로 실행 가능한 바이너리.

`snap` / `use` / `upgrade` 는 snap 캐시를 공유하며, `download` 는 기본적으로 아카이브 캐시를 사용한다.
:::

::: tip `clear` 는 다른 정책을 쓴다: 아카이브는 저장소당 N개 버전을 유지하며(기본 5), snap 은 `.default-version`(활성 바이너리)만 유지한다.
snap 기본 버전은 `clear` 로부터 보호된다. 완전히 지우려면 `rm <owner/repo>` 또는 `purge` 를 사용한다.
:::


## 예시

모든 캐시 항목 나열 (KIND / REPO / VERSION / BYTES 열)

```sh
x eget cache ls
```

세 개의 캐시(archive / snap / use list) 경로와 크기 표시

```sh
x eget cache info
```

비우기: archive는 저장소당 5개 버전을 유지하고, snap은 .default-version만 유지

```sh
x eget cache clear 5
```

저장소의 archive + snap 캐시 제거

```sh
x eget cache rm jqlang/jq
```

URL 로 삭제 (owner/repo 와 동일)

```sh
x eget cache rm https://github.com/jqlang/jq
```

모두 삭제(되돌릴 수 없음)

```sh
x eget cache purge
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | archive + snap 캐시 항목 나열 (TSV: KIND / REPO / VERSION / BYTES / PATH) |
| [x eget cache info](#x-eget-cache-info) | 세 개의 캐시 경로와 크기 표시 |
| [x eget cache clear](#x-eget-cache-clear) | 오래된 버전 정리 (archive는 저장소당 N개, 기본 5개 유지; snap은 .default-version 유지) |
| [x eget cache purge](#x-eget-cache-purge) | 두 캐시 모두 삭제(되돌릴 수 없음) |
| [x eget cache rm](#x-eget-cache-rm) | 두 캐시에서 단일 저장소 제거 |


### x eget cache ls

archive + snap 캐시 항목 나열 (TSV: KIND / REPO / VERSION / BYTES / PATH)


- **예시**:

모든 캐시 항목 나열

```sh
x eget cache ls
```

처음 몇 개 항목 표시

```sh
x eget cache ls | head
```

- **사용법**:

```sh
x eget cache ls
```

### x eget cache info

세 개의 캐시 경로와 크기 표시


- **예시**:

archive / snap / use list 경로와 크기 표시

```sh
x eget cache info
```

- **사용법**:

```sh
x eget cache info
```

### x eget cache clear

오래된 버전 정리 (archive는 저장소당 N개, 기본 5개 유지; snap은 .default-version 유지)


- **예시**:

비우기: archive는 저장소당 5개 버전을 유지하고, snap은 .default-version만 유지

```sh
x eget cache clear 5
```

모든 아카이브 제거, snap 은 .default-version만 유지

```sh
x eget cache clear 0
```

- **사용법**:

```sh
x eget cache clear
```

### x eget cache purge

두 캐시 모두 삭제(되돌릴 수 없음)


- **예시**:

모두 삭제(되돌릴 수 없음; 다음 use/snap 에서 다시 다운로드함)

```sh
x eget cache purge
```

- **사용법**:

```sh
x eget cache purge
```

### x eget cache rm

두 캐시에서 단일 저장소 제거


- **예시**:

owner/repo 로 삭제

```sh
x eget cache rm jqlang/jq
```

URL 로 삭제 (owner/repo 와 동일)

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **사용법**:

```sh
x eget cache rm
```