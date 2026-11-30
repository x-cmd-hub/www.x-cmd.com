---
url: /ko/mod/eget/snap.md
---
# x eget snap

PATH에 설치하지 않고 즉시 다운로드하여 실행한다; npx와 같다


::: tip
첫 실행에는 다운로드하여 로컬에 캐시하고, 이후 실행에는 네트워크 오버헤드가 없습니다.
:::

::: tip
--auto-check-update 1d: 1일 후 GitHub Release를 자동으로 확인하여 새 버전을 찾는다. 최소 간격은 5m이며, 실패 시 재시도 전까지 동일한 5m 대기 시간이 적용된다.
:::


## 예시

ripgrep을 직접 실행한다

```sh
x eget snap BurntSushi/ripgrep --version
```

확장자로 파일을 검색한다

```sh
x eget snap sharkdp/fd -e py -e js .
```

tmux 안에서 fzf를 실행한다

```sh
x eget snap junegunn/fzf --tmux
```

매일 자동으로 업데이트를 확인한다

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

특정 버전을 실행한다

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

업데이트 확인을 강제한다

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## 사용법

```sh
x eget snap [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--auto-check-update` |  | 주기적으로 GitHub Release를 확인하여 새 버전을 찾는다 (예: 1d, 1h, 5m, 최소 5m) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--update` | 캐시를 무시하고 업데이트 확인을 강제한다 |
| `-t`, `--tag` | 버전 태그를 지정한다 |
| `-s`, `--system` | 대상 플랫폼을 지정한다 (예: linux/amd64) |
| `-q`, `--quiet` | 조용한 모드 |
