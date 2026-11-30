---
url: /ko/mod/eget/download.md
---
# x eget download

바이너리를 다운로드해 설치 — 기본 동작이며 서브커맨드를 생략할 수 있습니다(`x eget <repo>`)

## 예시

기본 바이너리를 현재 디렉터리에 다운로드

```sh
x eget BurntSushi/ripgrep
```

지정한 디렉터리에 다운로드

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

특정 버전 다운로드

```sh
x eget --tag v2.42.1 cli/cli
```

크로스 플랫폼 다운로드

```sh
x eget --system linux/amd64 cli/cli
```

다운로드만 하고 압축 해제 건너뛰기

```sh
x eget --download-only cli/cli
```

## 사용법

```sh
x eget download [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--to` |  | 설치 대상 디렉터리(기본값: 현재 디렉터리) |
| `-t`, `--tag` |  | 버전 태그 지정 |
| `-s`, `--system` |  | 대상 플랫폼 지정(예: linux/amd64, darwin/arm64) |
| `--speed-limit` |  | 정지 판정 임계값(바이트/초); N초 동안 이 값 미만이면 중단하고 미러를 통해 재시도한다 (기본값 50000) |
| `--speed-time` |  | 미러로 전환하기까지 지속되는 저속의 초 수 (기본값 5) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--download-only` | 아카이브를 tmp 에만 내려받고 압축 해제하지 않음 |
| `--source` | 미리 빌드된 바이너리 대신 소스 tarball을 다운로드한다 |
| `--pre-release` | 프리릴리스 버전을 허용한다 |
| `--forge` | 포지를 지정한다 (github / gitlab / codeberg) |
| `-q`, `--quiet` | 조용한 모드 |
| `--no-verify` | SHA-256 검증을 건너뛴다 |
| `--no-mirror` | eget 호스팅을 비활성화하고 항상 직접 다운로드한다 |
