---
url: /ko/mod/advise/autoload.md
---
# x advise autoload

x-cmd 명령 완성의 자동 로드 모드 관리


::: tip auto: 자동 로드(기본값). x-cmd/advise 및 bash/zsh-completion을 로드하기 전에 bash/zsh-completion과 carapace가 이미 로드되었는지 확인하여 x-cmd 완성이 이를 덮어쓰지 않도록 합니다.
all: x-cmd 명령과 x-cmd/advise 및 bash/zsh-completion을 포함한 모든 완성을 로드합니다.

x: x-cmd/advise 및 bash/zsh-completion을 로드하지 않고 x-cmd 명령 완성만 로드합니다.

never: x-cmd 명령 완성 기능을 모두 비활성화합니다.
:::


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | 현재 자동 로드 모드 가져오기 (기본값 auto) |
| [x advise autoload set](#x-advise-autoload-set) | 현재 자동 로드 모드 설정 |


### x advise autoload get

현재 자동 로드 모드 가져오기 (기본값 auto)


- **사용법**:

```sh
x advise autoload get
```

### x advise autoload set

현재 자동 로드 모드 설정


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | 자동 로드(기본값). x-cmd/advise 및 bash/zsh-completion을 로드하기 전에 bash/zsh-completion과 carapace가 이미 로드되었는지 확인하여 x-cmd 완성이 이를 덮어쓰지 않도록 합니다 |
| [x advise autoload set all](#x-advise-autoload-set-all) | x-cmd 명령과 x-cmd/advise, bash/zsh-completion을 포함한 모든 완성을 로드합니다 |
| [x advise autoload set x](#x-advise-autoload-set-x) | x-cmd/advise 및 bash/zsh-completion을 로드하지 않고 x-cmd 명령 완성만 로드합니다 |
| [x advise autoload set never](#x-advise-autoload-set-never) | x-cmd 명령 완성 기능을 모두 비활성화합니다 |


### x advise autoload set auto

자동 로드(기본값). x-cmd/advise 및 bash/zsh-completion을 로드하기 전에 bash/zsh-completion과 carapace가 이미 로드되었는지 확인하여 x-cmd 완성이 이를 덮어쓰지 않도록 합니다


- **사용법**:

```sh
x advise autoload set auto
```

### x advise autoload set all

x-cmd 명령과 x-cmd/advise, bash/zsh-completion을 포함한 모든 완성을 로드합니다


- **사용법**:

```sh
x advise autoload set all
```

### x advise autoload set x

x-cmd/advise 및 bash/zsh-completion을 로드하지 않고 x-cmd 명령 완성만 로드합니다


- **사용법**:

```sh
x advise autoload set x
```

### x advise autoload set never

x-cmd 명령 완성 기능을 모두 비활성화합니다


- **사용법**:

```sh
x advise autoload set never
```