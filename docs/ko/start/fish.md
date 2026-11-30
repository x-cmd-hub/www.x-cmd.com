---
url: /ko/start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## 개요

fish(Friendly Interactive Shell)는 사용하기 편하고 지적인 명령줄 shell입니다. x-cmd 툴킷은 fish와 통합해 명령줄 여정을 더 즐겁고 효율적으로 만들어 줍니다.

## x-cmd 설치하기

::::ol
:::li 한 줄 설치
curl 또는 wget로 설치합니다:

```bash
curl https://get.x-cmd.com | sh
```

또는

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li 시작 시 자동 로드
fish가 시작할 때 x-cmd를 자동으로 불러오도록 설정합니다:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

현재 shell(bash 등)에 이미 x 명령어가 있다면 이렇게 쓸 수 있습니다:

```bash
x fish --setup
```
:::
::::

:::info 팁
- fish가 설치돼 있지 않나요? `x fish`가 최신 안정 버전을 받아서 실행해 줍니다
- `x fish`는 시스템에 설치된 fish를 우선 사용하고, 없으면 자동으로 다운로드합니다
:::

## 테마 커스터마이징

x-cmd의 [theme 모듈](/ko/mod/theme.md)은 POSIX shell만 지원하지만, x-cmd를 통해 ohmyposh와 starship 테마를 쓸 수 있습니다:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd는 전용 [starship](/ko/mod/starship.md), [ohmyposh](/ko/mod/ohmyposh.md) 모듈을 제공하며 자동 설치, 설정, 테마 미리보기 기능을 지원합니다.

:::info 중요한 참고 사항
- 테마를 설정하면 fish는 x-cmd와 함께 시작할 때 자동으로 이를 불러옵니다. 수동 설정은 필요 없습니다
- ohmyposh는 3.3 미만 fish 버전에 대한 지원이 제한적입니다. 3.3 이상으로 업그레이드하거나 starship를 쓰는 것을 권장합니다
:::

## 스마트 완성

x-cmd를 시작하면 fish의 명령어 완성 기능이 자동으로 활성화됩니다.

## `x fish --setup`이 하는 일

fish는 기본적으로 `$HOME/.config/fish/config.fish` 파일을 읽습니다. `x fish --setup`은 파일 맨 앞에 다음 줄을 추가합니다:

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

`$HOME/.x-cmd.root/local/data/fish/rc.fish` 파일도 함께 초기화합니다. 소스 코드는 [x-cmd 저장소](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish)에서 볼 수 있습니다.

## `x fish`: fish 스크립트 실행

fish를 미리 설치하지 않았더라도 `x fish`로 fish 스크립트를 받아서 실행할 수 있습니다:

```bash
x fish                  # 대화형 fish shell

x hi.fish               # 현재 디렉터리의 hi.fish 실행
x fish hi.fish          # 같은 동작의 명령어

x ljh:hi.fish           # x-cmd hub에서 작성자 ljh가 공유한 스크립트 실행
x fish ljh:hi.fish      # 같은 동작의 명령어
```

[x-cmd hub 서비스](https://hub.x-cmd.com)에 대한 자세한 내용은 [hub 모듈 문서](/ko/mod/hub.md)를 참고하세요.

## fish 스크립트에서 x-cmd 쓰기

### x-cmd가 이미 설치된 경우

환경에 x-cmd가 이미 설치돼 있다면 `x fish`로 스크립트를 실행합니다:

```fish
# v0.5.10 이상 지원
source $HOME/.x-cmd.root/boot/rc.fish

# 이제 스크립트에서 x 명령어를 쓸 수 있습니다
```

**참고:**
- 다른 shell과 달리 fish는 스크립트 실행 시(비대화형 모드) 기본으로 `config.fish`를 읽습니다
- 읽지 않게 하려면 `--no-config` 또는 `-N` 플래그를 쓰세요

### x-cmd를 필요할 때 설치하기

fish 스크립트에서 필요할 때 x-cmd를 설치합니다 (curl 또는 wget이 설치돼 있는지 확인하세요):

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# v0.5.10 이상 지원
source $HOME/.x-cmd.root/boot/rc.fish
# 이제 스크립트에서 x 명령어를 쓸 수 있습니다
```

궁금한 점이 있으면 [x-cmd 소스 저장소](https://github.com/x-cmd/x-cmd)에서 편하게 [피드백을 보내 주세요](/ko/start/community.md).
