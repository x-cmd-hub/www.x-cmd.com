---
url: /ko/mod/advise/man.md
---
# x advise man

x-cmd/advise 및 bash/zsh-completion의 advise jso 파일 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | 현재 x-cmd/advise 및 completion이 지원하는 완성 명령 목록 표시 |
| [x advise man update](#x-advise-man-update) | x-cmd/advise 및 completion 패키지 업데이트 확인 |
| [x advise man rm](#x-advise-man-rm) | x-cmd/advise 또는 bash/zsh-completion에서 지정한 완성 파일 삭제 |
| [x advise man which](#x-advise-man-which) | x-cmd/advise 또는 bash/zsh-completion에서 지정한 완성 파일 경로를 반환합니다 |
| [x advise man load](#x-advise-man-load) | x-cmd/advise 또는 bash/zsh-completion을 사용하여 명령 완성을 불러옵니다 |


### x advise man ls

현재 x-cmd/advise 및 completion이 지원하는 완성 명령 목록 표시



::: warning
BASH_VERSION이 4.2보다 작으면 bash-completion을 사용할 수 없습니다
:::


- **사용법**:

```sh
x advise man ls
```

### x advise man update

x-cmd/advise 및 completion 패키지 업데이트 확인


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | 강제 업데이트로 x-cmd/advise 패키지를 다운로드합니다 |
| [x advise man update completion](#x-advise-man-update-completion) | 강제 업데이트로 bash/zsh-completion 패키지를 다운로드합니다 |
| [x advise man update all](#x-advise-man-update-all) | 강제 업데이트로 x-cmd/advise 및 bash/zsh-completion 패키지를 다운로드합니다 |


### x advise man update x-cmd

강제 업데이트로 x-cmd/advise 패키지를 다운로드합니다


- **사용법**:

```sh
x advise man update x-cmd
```

### x advise man update completion

강제 업데이트로 bash/zsh-completion 패키지를 다운로드합니다


- **사용법**:

```sh
x advise man update completion
```

### x advise man update all

강제 업데이트로 x-cmd/advise 및 bash/zsh-completion 패키지를 다운로드합니다


- **사용법**:

```sh
x advise man update all
```

### x advise man rm

x-cmd/advise 또는 bash/zsh-completion에서 지정한 완성 파일 삭제


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | x-cmd/advise에서 지정한 완성 파일 삭제 |
| [x advise man rm completion](#x-advise-man-rm-completion) | bash/zsh-completion에서 지정한 완성 파일 삭제 |


### x advise man rm x-cmd

x-cmd/advise에서 지정한 완성 파일 삭제


- **사용법**:

```sh
x advise man rm x-cmd <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | x-cmd/advise 완성 파일 |


### x advise man rm completion

bash/zsh-completion에서 지정한 완성 파일 삭제


- **사용법**:

```sh
x advise man rm completion <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | bash/zsh-completion 완성 파일 |


### x advise man which

x-cmd/advise 또는 bash/zsh-completion에서 지정한 완성 파일 경로를 반환합니다



::: warning
BASH_VERSION이 4.2보다 작으면 bash-completion을 사용할 수 없습니다
:::


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | x-cmd/advise에서 지정한 완성 파일 경로를 반환합니다 |
| [x advise man which completion](#x-advise-man-which-completion) | bash/zsh-completion에서 지정한 완성 파일 경로를 반환합니다 |


### x advise man which x-cmd

x-cmd/advise에서 지정한 완성 파일 경로를 반환합니다



::: tip
`x advise man ls x-cmd`를 사용하여 advise 중 어떤 명령에 완성이 있는지 확인하세요
:::


- **사용법**:

```sh
x advise man which x-cmd <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | x-cmd/advise 완성 파일 |


### x advise man which completion

bash/zsh-completion에서 지정한 완성 파일 경로를 반환합니다



::: tip
`x advise man ls completion`를 사용하여 bash/zsh-completion 중 어떤 명령에 완성이 있는지 확인하세요
:::


- **사용법**:

```sh
x advise man which completion <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | bash/zsh-completion 완성 파일 |


### x advise man load

x-cmd/advise 또는 bash/zsh-completion을 사용하여 명령 완성을 불러옵니다



::: warning
BASH_VERSION이 4.2보다 작으면 bash-completion을 사용할 수 없습니다
:::


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | x-cmd/advise을 사용하여 명령 완성을 불러옵니다 |
| [x advise man load completion](#x-advise-man-load-completion) | bash/zsh-completion을 사용하여 명령 완성을 불러옵니다 |
| [x advise man load all](#x-advise-man-load-all) | x-cmd/advise 및 bash/zsh-completion을 사용하여 명령 완성을 불러옵니다 |


### x advise man load x-cmd

x-cmd/advise을 사용하여 명령 완성을 불러옵니다


- **사용법**:

```sh
x advise man load x-cmd <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | x-cmd/advise 완성 파일 |


### x advise man load completion

bash/zsh-completion을 사용하여 명령 완성을 불러옵니다


- **사용법**:

```sh
x advise man load completion
```

### x advise man load all

x-cmd/advise 및 bash/zsh-completion을 사용하여 명령 완성을 불러옵니다


- **사용법**:

```sh
x advise man load all
```