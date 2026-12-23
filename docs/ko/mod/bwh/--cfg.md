---
url: /ko/mod/bwh/--cfg.md
---
# x bwh --cfg

설정 파일을 관리합니다.


::: warning
x bwh --cfg load 명령으로 관련 파일 내용을 불러온 후에는 현재 터미널 환경에서 x bwh --cfg cat 명령으로 파일 내용을 볼 수 없습니다.
:::


## 예시

설정 파일의 설정 항목 veid 값을 1234567 로, apikey 값을 private_XXXXXXXX 로 설정

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

X 라는 이름의 profile 파일에서 veid 의 값을 가져와 표준 출력으로 출력한다

```sh
x bwh --cfg get --profile X veid
```

config yml 파일의 해당 필드 값을 가져와 대응하는 변수에 할당한 후 표준 출력으로 출력한다

```sh
x bwh --cfg var veid=veid && echo $veid
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | VEID 와 API KEY 값을 다시 설정 |
| [x bwh --cfg load](#x-bwh-cfg-load) | config yml 파일을 지정하여 해당 접두사 변수를 생성하는 변수를 불러오며, 비어 있으면 기본 config 사용 |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | config yml 파일이 생성한 해당 접두사를 지정하는 변수를 언로드한다 |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | config yml 파일이 생성한 해당 접두사를 지정하는 변수를 다시 불러오며, 비어 있으면 기본 config 사용 |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | 지정한 변수 접두사를 가진 변수가 로드되었는지 확인한다 |
| [x bwh --cfg current](#x-bwh-cfg-current) | 현재 프로필 정보를 본다 |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | 설정 파일 제거 |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | 설정 파일을 읽고 표시한다 |
| [x bwh --cfg set](#x-bwh-cfg-set) | 설정 파일의 설정 항목 veid 와 apikey 에 해당하는 값을 설정한다 |
| [x bwh --cfg get](#x-bwh-cfg-get) | 설정 파일의 설정 정보를 가져온다 |
| [x bwh --cfg var](#x-bwh-cfg-var) | 설정 파일의 변수를 설정한다 |


### x bwh --cfg init

VEID 와 API KEY 값을 다시 설정


- **예시**:

VEID 와 API KEY 값을 다시 설정

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **사용법**:

```sh
x bwh --cfg init <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

config yml 파일을 지정하여 해당 접두사 변수를 생성하는 변수를 불러오며, 비어 있으면 기본 config 사용


- **예시**:

지정한 config yml 파일을 불러온다

```sh
x bwh --cfg load <config yml file>
```

- **사용법**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

config yml 파일이 생성한 해당 접두사를 지정하는 변수를 언로드한다


- **예시**:

지정한 config yml 파일을 언로드한다

```sh
x bwh --cfg unload <config yml file>
```

- **사용법**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

config yml 파일이 생성한 해당 접두사를 지정하는 변수를 다시 불러오며, 비어 있으면 기본 config 사용


- **예시**:

지정한 config yml 파일을 다시 불러온다

```sh
x bwh --cfg reload <config yml file>
```

- **사용법**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

지정한 변수 접두사를 가진 변수가 로드되었는지 확인한다


- **사용법**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

현재 프로필 정보를 본다


- **사용법**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

설정 파일 제거


- **예시**:

test 라는 이름의 프로필 정보를 제거한다

```sh
x bwh --cfg rm --profile test
```

- **사용법**:

```sh
x bwh --cfg rm <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

설정 파일을 읽고 표시한다


- **예시**:

demo_config.yml 이라는 이름의 설정 파일 내용을 읽고 표시한다

```sh
x bwh --cfg cat --config demo_config.yml
```

- **사용법**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

설정 파일의 설정 항목 veid 와 apikey 에 해당하는 값을 설정한다


- **예시**:

설정 파일의 설정 항목 veid 값을 1234567 로, apikey 값을 private_XXXX 로 설정

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **사용법**:

```sh
x bwh --cfg set <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

설정 파일의 설정 정보를 가져온다


- **예시**:

프로필 이름이 test 인 veid 의 값을 가져온다

```sh
x bwh --cfg get --profile test veid
```

- **사용법**:

```sh
x bwh --cfg get <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

설정 파일의 변수를 설정한다


- **예시**:

프로필 변수 veid 의 값을 veid 값으로 설정하고 veid 의 값을 표준 출력으로 인쇄한다

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **사용법**:

```sh
x bwh --cfg var <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` |  |
