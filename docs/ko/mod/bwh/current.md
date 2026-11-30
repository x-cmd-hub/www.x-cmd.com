---
url: /ko/mod/bwh/current.md
---
# x bwh current

현재 VPS 구성을 확인하거나 변경합니다.

## 예시

현재 환경에 VEID를 설정합니다.  이후 명령이 영향을 미칠 VPS가 결정됩니다.

```sh
x bwh current set veid=<new_veid>
```

현재 VPS 구성(구성 파일 경로, 프로필 이름, VEID, API 키, 프록시 설정)을 콘솔에 출력합니다.

```sh
x bwh current print
```

현재 VPS 구성 파일의 경로를 가져와 변수 `x_`에 할당합니다.

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

현재 선택된 VPS의 VEID를 가져옵니다.

```sh
x bwh current getor veid
```

현재 VPS의 API 키를 설정합니다.

```sh
x bwh current import apikey:=<API KEY>
```

현재 VPS의 구성 변수를 지웁니다.

```sh
x bwh current clear
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | 현재 VPS 필드의 값을 설정하고, 변수로 현재 환경에 저장하며, 여러 필드를 한 번에 설정할 수 있습니다 |
| [x bwh current ls](#x-bwh-current-ls) | 현재 VPS의 모든 필드 값을 나열합니다 |
| [x bwh current lsi](#x-bwh-current-lsi) | 현재 VPS의 모든 필드와 대응하는 환경 변수를 나열합니다 |
| [x bwh current get](#x-bwh-current-get) | 현재 VPS의 해당 필드 값을 가져와 stdout 으로 출력합니다 |
| [x bwh current get_](#x-bwh-current-get) | 현재 VPS에 해당하는 profile 필드의 값을 가져와 지정된 변수 `x_`에 할당합니다 |
| [x bwh current getor](#x-bwh-current-getor) | 현재 VPS에 해당하는 필드의 값을 가져오고, 없으면 기본값을 사용한 뒤 stdout으로 출력합니다 |
| [x bwh current print](#x-bwh-current-print) | 현재 VPS의 지정된 매개변수 정보를 표시합니다 |
| [x bwh current import](#x-bwh-current-import) | 현재 VPS에 해당하는 필드의 값을 가져와 대응하는 변수에 할당하며, 여러 변수를 한 번에 할당할 수 있습니다 |
| [x bwh current clear](#x-bwh-current-clear) | 지정된 config yml 파일을 지웁니다. 비워 두면 기본 구성을 사용합니다 |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

현재 VPS 필드의 값을 설정하고, 변수로 현재 환경에 저장하며, 여러 필드를 한 번에 설정할 수 있습니다


- **사용법**:

```sh
x bwh current set
```

### x bwh current ls

현재 VPS의 모든 필드 값을 나열합니다


- **사용법**:

```sh
x bwh current ls
```

### x bwh current lsi

현재 VPS의 모든 필드와 대응하는 환경 변수를 나열합니다


- **사용법**:

```sh
x bwh current lsi
```

### x bwh current get

현재 VPS의 해당 필드 값을 가져와 stdout 으로 출력합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | 현재 VPS의 VEID를 확인합니다 |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | 현재 VPS의 API Key를 확인합니다 |
| [x bwh current get config](#x-bwh-current-get-config) | 현재 VPS의 구성 파일 경로를 확인합니다 |
| [x bwh current get profile](#x-bwh-current-get-profile) | 현재 VPS 환경의 profile name 필드 값을 확인합니다 |


### x bwh current get veid

현재 VPS의 VEID를 확인합니다


- **사용법**:

```sh
x bwh current get veid
```

### x bwh current get apikey

현재 VPS의 API Key를 확인합니다


- **사용법**:

```sh
x bwh current get apikey
```

### x bwh current get config

현재 VPS의 구성 파일 경로를 확인합니다


- **사용법**:

```sh
x bwh current get config
```

### x bwh current get profile

현재 VPS 환경의 profile name 필드 값을 확인합니다


- **사용법**:

```sh
x bwh current get profile
```

### x bwh current get_

현재 VPS에 해당하는 profile 필드의 값을 가져와 지정된 변수 `x_`에 할당합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | 현재 VPS의 구성 파일 경로를 확인합니다 |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | 현재 VPS 환경의 profile name 필드 값을 확인합니다 |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | 현재 VPS의 VEID를 확인합니다 |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | 현재 VPS의 API Key를 확인합니다 |


### x bwh current get_ config

현재 VPS의 구성 파일 경로를 확인합니다


- **사용법**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

현재 VPS 환경의 profile name 필드 값을 확인합니다


- **사용법**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

현재 VPS의 VEID를 확인합니다


- **사용법**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

현재 VPS의 API Key를 확인합니다


- **사용법**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

현재 VPS에 해당하는 필드의 값을 가져오고, 없으면 기본값을 사용한 뒤 stdout으로 출력합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | 현재 VPS의 VEID 필드 값을 가져와 stdout으로 출력합니다 |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | 현재 VPS의 API Key 필드 값을 가져와 stdout으로 출력합니다 |
| [x bwh current getor config](#x-bwh-current-getor-config) | 현재 VPS의 구성 파일 경로를 가져와 stdout으로 출력합니다 |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | 현재 VPS 환경의 구성 파일 name 필드 값을 가져와 stdout으로 출력합니다 |


### x bwh current getor veid

현재 VPS의 VEID 필드 값을 가져와 stdout으로 출력합니다


- **사용법**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

현재 VPS의 API Key 필드 값을 가져와 stdout으로 출력합니다


- **사용법**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

현재 VPS의 구성 파일 경로를 가져와 stdout으로 출력합니다


- **사용법**:

```sh
x bwh current getor config
```

### x bwh current getor profile

현재 VPS 환경의 구성 파일 name 필드 값을 가져와 stdout으로 출력합니다


- **사용법**:

```sh
x bwh current getor profile
```

### x bwh current print

현재 VPS의 지정된 매개변수 정보를 표시합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | 현재 VPS의 구성 정보 파일 |
| [x bwh current print profile](#x-bwh-current-print-profile) | 현재 VPS 환경의 프로필 |
| [x bwh current print veid](#x-bwh-current-print-veid) | 현재 VPS의 VEID를 표시합니다 |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | 현재 VPS의 API Key를 표시합니다 |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | 현재 VPS의 프록시 정보를 표시합니다 |


### x bwh current print config

현재 VPS의 구성 정보 파일


- **사용법**:

```sh
x bwh current print config
```

### x bwh current print profile

현재 VPS 환경의 프로필


- **사용법**:

```sh
x bwh current print profile
```

### x bwh current print veid

현재 VPS의 VEID를 표시합니다


- **사용법**:

```sh
x bwh current print veid
```

### x bwh current print apikey

현재 VPS의 API Key를 표시합니다


- **사용법**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

현재 VPS의 프록시 정보를 표시합니다


- **사용법**:

```sh
x bwh current print proxy
```

### x bwh current import

현재 VPS에 해당하는 필드의 값을 가져와 대응하는 변수에 할당하며, 여러 변수를 한 번에 할당할 수 있습니다


- **사용법**:

```sh
x bwh current import
```

### x bwh current clear

지정된 config yml 파일을 지웁니다. 비워 두면 기본 구성을 사용합니다


- **사용법**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **사용법**:

```sh
x bwh current let
```