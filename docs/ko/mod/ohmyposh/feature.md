---
url: /ko/mod/ohmyposh/feature.md
---
# x ohmyposh feature

현재 테마의 feature 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | 전역 테마 feature를 설정합니다. 터미널 환경을 지정하지 않으면 기본 터미널 환경의 값이 변경됩니다. |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | 전역 feature 설정 파일 보기 |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | 현재 환경에서 지정한 feature의 값 가져오기 |


### x ohmyposh feature use

전역 테마 feature를 설정합니다. 터미널 환경을 지정하지 않으면 기본 터미널 환경의 값이 변경됩니다.


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | 기본 zsh 플러그인 로드 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

기본 zsh 플러그인 로드 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **사용법**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

전역 feature 설정 파일 보기


- **사용법**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

현재 환경에서 지정한 feature의 값 가져오기


- **사용법**:

```sh
x ohmyposh feature get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | feature<br>`zshplugin` |
