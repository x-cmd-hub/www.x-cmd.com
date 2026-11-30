---
url: /ko/mod/starship/feature.md
---
# x starship feature

현재 테마의 기능 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x starship feature use](#x-starship-feature-use) | 전역 테마 기능을 설정합니다. 터미널 환경을 지정하지 않으면 기본 터미널 환경의 값이 변경됩니다. |
| [x starship feature cat](#x-starship-feature-cat) | 전역 feature 설정 파일 보기 |
| [x starship feature get](#x-starship-feature-get) | 현재 환경에서 지정한 feature의 값 가져오기 |


### x starship feature use

전역 테마 기능을 설정합니다. 터미널 환경을 지정하지 않으면 기본 터미널 환경의 값이 변경됩니다.


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x starship feature use zshplugin](#x-starship-feature-use-zshplugin) | 기본 zsh 플러그인 불러오기 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x starship feature use zshplugin

기본 zsh 플러그인 불러오기 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **사용법**:

```sh
x starship feature use zshplugin <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x starship feature cat

전역 feature 설정 파일 보기


- **사용법**:

```sh
x starship feature cat
```

### x starship feature get

현재 환경에서 지정한 feature의 값 가져오기


- **사용법**:

```sh
x starship feature get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 기능<br>`zshplugin` |
