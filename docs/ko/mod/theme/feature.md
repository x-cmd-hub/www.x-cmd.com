---
url: /ko/mod/theme/feature.md
---
# x theme feature

현재 테마의 feature 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x theme feature use](#x-theme-feature-use) | 전역 테마 feature 설정. terminal 환경을 지정하지 않으면 기본 terminal 환경의 값이 변경됩니다. |
| [x theme feature try](#x-theme-feature-try) | 현재 terminal 환경의 테마 feature 설정 |
| [x theme feature reload](#x-theme-feature-reload) | 현재 환경의 feature 설정 다시 불러오기 |
| [x theme feature cat](#x-theme-feature-cat) | 전역 feature 설정 파일 보기 |
| [x theme feature get](#x-theme-feature-get) | 현재 환경에서 지정한 feature의 값 가져오기 |


### x theme feature use

전역 테마 feature 설정. terminal 환경을 지정하지 않으면 기본 terminal 환경의 값이 변경됩니다.



::: tip symbol topic을 사용자 정의할 때 symbol의 형식은 (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;) 이며, SEP는 임의의 한 문자일 수 있습니다
예: symbol --custom /$/$/%/
:::


- **예시**:

transient 기능이 기본적으로 활성화되도록 전역 테마 feature 설정

```sh
x theme feature use transient_enable always
```

transient 기능이 기본적으로 비활성화되도록 전역 테마 feature 설정

```sh
x theme feature use transient_enable never
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x theme feature use transient_enable](#x-theme-feature-use-transient-enable) | transient 기능 활성화 |
| [x theme feature use transient_cwd](#x-theme-feature-use-transient-cwd) | transient cwd 기능을 활성화하면 서로 다른 디렉터리에서 프롬프트가 표시됩니다. |
| [x theme feature use transient_time](#x-theme-feature-use-transient-time) | transient cwd 기능을 활성화하면 transient ps1에 시간이 표시됩니다 |
| [x theme feature use symbol](#x-theme-feature-use-symbol) | symbol 기능 선택 |
| [x theme feature use emoji](#x-theme-feature-use-emoji) | emoji 기능 선택 |
| [x theme feature use zshplugin](#x-theme-feature-use-zshplugin) | 기본 zsh 플러그인 불러오기 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature use exectime](#x-theme-feature-use-exectime) | 명령 실행 시간을 기록합니다, 이 기능을 지원하는 테마는 일부뿐입니다 |


### x theme feature use transient_enable

transient 기능 활성화


- **사용법**:

```sh
x theme feature use transient_enable <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_cwd

transient cwd 기능을 활성화하면 서로 다른 디렉터리에서 프롬프트가 표시됩니다.


- **사용법**:

```sh
x theme feature use transient_cwd <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_time

transient cwd 기능을 활성화하면 transient ps1에 시간이 표시됩니다


- **사용법**:

```sh
x theme feature use transient_time <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use symbol

symbol 기능 선택


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x theme feature use symbol --topic](#x-theme-feature-use-symbol-topic) | 기존 symbol topic 선택 |
| [x theme feature use symbol --custom](#x-theme-feature-use-symbol-custom) | 사용자 정의 symbol topic |


### x theme feature use symbol --topic

기존 symbol topic 선택


- **사용법**:

```sh
x theme feature use symbol --topic|-t <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | topic 이름<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature use symbol --custom

사용자 정의 symbol topic


- **사용법**:

```sh
x theme feature use symbol --custom|-c <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | symbol 문자열 |


### x theme feature use emoji

emoji 기능 선택


- **예시**:

현재 테마에 커피 emoji 사용

```sh
x theme feature try emoji ☕
```

curl을 사용하여 현재 테마에 날씨 emoji 가져오기

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **사용법**:

```sh
x theme feature use emoji [SUB_COMMAND] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 정의 emoji<br>`undefined` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x theme feature use emoji --topic](#x-theme-feature-use-emoji-topic) | 기존 emoji topic 선택 |


### x theme feature use emoji --topic

기존 emoji topic 선택


- **사용법**:

```sh
x theme feature use emoji --topic|-t <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | topic 이름 |


### x theme feature use zshplugin

기본 zsh 플러그인 불러오기 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **사용법**:

```sh
x theme feature use zshplugin <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use exectime

명령 실행 시간을 기록합니다, 이 기능을 지원하는 테마는 일부뿐입니다


- **사용법**:

```sh
x theme feature use exectime <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try

현재 terminal 환경의 테마 feature 설정



::: tip symbol topic을 사용자 정의할 때 symbol의 형식은 (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;) 이며, SEP는 임의의 한 문자일 수 있습니다
예: symbol --custom /$/$/%/
:::


- **예시**:

현재 terminal 환경의 테마 설정. transient 기능은 기본적으로 활성화됩니다.

```sh
x theme feature try transient_enable always
```

현재 terminal 환경의 테마 설정. transient 기능은 기본적으로 비활성화됩니다.

```sh
x theme feature try transient_enable never
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x theme feature try transient_enable](#x-theme-feature-try-transient-enable) | transient 기능 활성화 |
| [x theme feature try transient_cwd](#x-theme-feature-try-transient-cwd) | transient cwd 기능을 활성화하면 서로 다른 디렉터리에서 프롬프트가 표시됩니다. |
| [x theme feature try transient_time](#x-theme-feature-try-transient-time) | transient cwd 기능을 활성화하면 transient ps1에 시간이 표시됩니다 |
| [x theme feature try symbol](#x-theme-feature-try-symbol) | symbol 기능 선택 |
| [x theme feature try emoji](#x-theme-feature-try-emoji) | emoji 기능 선택 |
| [x theme feature try zshplugin](#x-theme-feature-try-zshplugin) | 기본 zsh 플러그인 불러오기 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature try exectime](#x-theme-feature-try-exectime) | 명령 실행 시간을 기록합니다, 이 기능을 지원하는 테마는 일부뿐입니다 |


### x theme feature try transient_enable

transient 기능 활성화


- **사용법**:

```sh
x theme feature try transient_enable <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_cwd

transient cwd 기능을 활성화하면 서로 다른 디렉터리에서 프롬프트가 표시됩니다.


- **사용법**:

```sh
x theme feature try transient_cwd <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_time

transient cwd 기능을 활성화하면 transient ps1에 시간이 표시됩니다


- **사용법**:

```sh
x theme feature try transient_time <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try symbol

symbol 기능 선택


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x theme feature try symbol --topic](#x-theme-feature-try-symbol-topic) | 기존 symbol topic 선택 |
| [x theme feature try symbol --custom](#x-theme-feature-try-symbol-custom) | 사용자 정의 symbol topic |


### x theme feature try symbol --topic

기존 symbol topic 선택


- **사용법**:

```sh
x theme feature try symbol --topic|-t <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | topic 이름<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature try symbol --custom

사용자 정의 symbol topic


- **사용법**:

```sh
x theme feature try symbol --custom|-c <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | symbol 문자열 |


### x theme feature try emoji

emoji 기능 선택


- **예시**:

현재 테마에 커피 emoji 사용

```sh
x theme feature try emoji ☕
```

curl을 사용하여 현재 테마에 날씨 emoji 가져오기

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **사용법**:

```sh
x theme feature try emoji [SUB_COMMAND] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 정의 emoji<br>`undefined` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x theme feature try emoji --topic](#x-theme-feature-try-emoji-topic) | 기존 emoji topic 선택 |


### x theme feature try emoji --topic

기존 emoji topic 선택


- **사용법**:

```sh
x theme feature try emoji --topic|-t <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | topic 이름 |


### x theme feature try zshplugin

기본 zsh 플러그인 불러오기 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **사용법**:

```sh
x theme feature try zshplugin <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try exectime

명령 실행 시간을 기록합니다, 이 기능을 지원하는 테마는 일부뿐입니다


- **사용법**:

```sh
x theme feature try exectime <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전략<br>`always` &#124; `never` &#124; `auto` |


### x theme feature reload

현재 환경의 feature 설정 다시 불러오기


- **사용법**:

```sh
x theme feature reload
```

### x theme feature cat

전역 feature 설정 파일 보기


- **사용법**:

```sh
x theme feature cat
```

### x theme feature get

현재 환경에서 지정한 feature의 값 가져오기


- **사용법**:

```sh
x theme feature get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 기능<br>`transient_enable` &#124; `transient_cwd` &#124; `transient_time` &#124; `symbol` &#124; `emoji` ... |
