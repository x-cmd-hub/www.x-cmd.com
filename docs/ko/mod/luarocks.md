---
url: /ko/mod/luarocks.md
---
# x luarocks

luarocks 확장 모듈


::: tip
`x luarocks help` 를 실행하면 luarocks 기본 명령의 도움말을 얻을 수 있습니다
:::


## 예시

lua-cjson 모듈 설치

```sh
x luarocks i lua-cjson
```

lua-cjson 모듈 제거

```sh
x luarocks remove lua-cjson
```

luarocks.cn 서버를 사용하여 https://luarocks.org 접근 속도를 높입니다

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## 소개



`x luarocks`는 luarocks 명령어를 강화한 모듈입니다. 주로 luarocks의 설치 설정을 단순화하고 luarocks 사용 경험을 개선하는 데 쓰입니다.



## x luarocks 모듈이 사용하는 luarocks 버전



`x luarocks`는 기본적으로 사용자가 현재 쓰고 있는 luarocks를 호출합니다. 사용자 환경에 luarocks가 없다면 `x luarocks` 모듈은 [x-cmd pkg 시스템이 제공하는 luarocks](https://x-cmd.com/pkg/luarocks)(luarocks 버전 3.11.0)를 설치하고 호출합니다.



x-cmd pkg 시스템이 제공하는 luarocks는 기본적으로 x-cmd pkg 시스템이 제공하는 lua 5.4.6을 사용합니다. 사용자는 luarocks의 해당 설정을 조정해 다른 버전의 lua를 선택할 수 있습니다.

**Windows 플랫폼**에서 x-cmd pkg 시스템이 제공하는 luarocks는 LuaRocks 공식 사전 컴파일 luarocks입니다.

**Linux 플랫폼**과 **MacOS 플랫폼**에서 x-cmd pkg 시스템은 LuaRocks 공식 소스 코드를 내려받아 [cosmo가 제공하는 make](https://x-cmd.com/mod/cosmo)로 luarocks를 컴파일하고 설치합니다.



## luarocks install 기능의 gcc, unzip 등 의존성 처리



`x luarocks install`은 기본적으로 사용자가 현재 쓰고 있는 gcc, unzip 같은 도구를 호출합니다. 이 도구들이 사용자 환경에 없다면 `x lua ensurecc` + `x cosmo use unzip`을 대안으로 제공합니다. 이 방법은 **root 권한** 없이 사용자에게 환경을 빠르게 구성해 주며, **Windows 플랫폼**, **Linux 플랫폼**, **MacOS 플랫폼** 모두에서 동작합니다.

`x lua ensurecc`와 `x cosmo use unzip`에 대한 자세한 정보는 [x-cmd mod](https://x-cmd.com/mod/)를 방문해 보세요.

## 사용법

```sh
x luarocks [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `luarocks` 하위 명령이나 옵션을 확장합니다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | 브라우저에서 luarocks 또는 Lua 모듈 정보를 확인합니다 |
| [x luarocks install](#x-luarocks-install) | Lua 모듈 설치 |
| [x luarocks proxy](#x-luarocks-proxy) | luarocks가 현재 사용 중인 프록시를 표시하거나 변경합니다 |
| [x luarocks admin](#x-luarocks-admin) | luarocks-admin을 사용하여 LuaRocks 저장소 관리 |
| [x luarocks help](#x-luarocks-help) | 명령에 대한 도움말을 표시합니다. |
| [x luarocks completion](#x-luarocks-completion) | 셸 자동 완성 스크립트를 출력합니다. |
| [x luarocks build](#x-luarocks-build) | rock을 빌드/컴파일합니다. |
| [x luarocks config](#x-luarocks-config) | LuaRocks 구성에 대한 정보를 조회합니다. |
| [x luarocks doc](#x-luarocks-doc) | 설치된 rock의 문서를 표시합니다. |
| [x luarocks download](#x-luarocks-download) | rocks 서버에서 특정 rock 파일을 다운로드합니다. |
| [x luarocks init](#x-luarocks-init) | LuaRocks를 사용하여 Lua 프로젝트용 디렉터리를 초기화합니다. |
| [x luarocks lint](#x-luarocks-lint) | rockspec의 구문을 검사합니다. |
| [x luarocks list](#x-luarocks-list) | 현재 설치된 rock을 나열합니다. |
| [x luarocks make](#x-luarocks-make) | rockspec을 사용하여 현재 디렉터리의 패키지를 컴파일합니다. |
| [x luarocks new_version](#x-luarocks-new-version) | rock의 새 버전에 대한 rockspec을 자동으로 작성합니다. |
| [x luarocks pack](#x-luarocks-pack) | 소스 또는 바이너리를 패키징하여 rock을 만듭니다. |
| [x luarocks path](#x-luarocks-path) | 현재 구성된 패키지 경로를 반환합니다. |
| [x luarocks purge](#x-luarocks-purge) | 트리에서 설치된 모든 rock을 제거합니다. |
| [x luarocks remove](#x-luarocks-remove) | rock을 제거합니다. |
| [x luarocks search](#x-luarocks-search) | LuaRocks 서버를 조회합니다. |
| [x luarocks show](#x-luarocks-show) | 설치된 rock에 대한 정보를 표시합니다. |
| [x luarocks test](#x-luarocks-test) | 현재 디렉터리에서 테스트 스위트를 실행합니다. |
| [x luarocks unpack](#x-luarocks-unpack) | rock의 내용을 풀습니다. |
| [x luarocks upload](#x-luarocks-upload) | rockspec을 공개 rocks 저장소에 업로드합니다. |
| [x luarocks which](#x-luarocks-which) | 주어진 모듈 이름에 해당하는 파일을 알려줍니다. |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | rockspec 파일의 템플릿을 작성합니다. |


### x luarocks open

브라우저에서 luarocks 또는 Lua 모듈 정보를 확인합니다


- **사용법**:

```sh
x luarocks open [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--home` | luarocks 공식 홈페이지를 확인합니다 |
| `--gh` | luarocks의 GitHub 저장소를 확인합니다 |
| `--search` | luarocks에서 Lua 모듈 검색 |


### x luarocks install

Lua 모듈 설치


- **사용법**:

```sh
x luarocks install|i <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Lua 모듈 |


### x luarocks proxy

luarocks가 현재 사용 중인 프록시를 표시하거나 변경합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | luarocks가 사용하는 프록시 목록 보기 |
| [x luarocks proxy use](#x-luarocks-proxy-use) | luarocks가 사용할 프록시를 설정합니다 |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | luarocks가 사용하는 프록시 설정을 해제합니다 |
| [x luarocks proxy try](#x-luarocks-proxy-try) | 현재 셸에서만 유효한 프록시를 설정합니다 |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | 현재 셸에서만 유효한 프록시 설정을 해제합니다 |


### x luarocks proxy ls

luarocks가 사용하는 프록시 목록 보기


- **사용법**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

luarocks가 사용할 프록시를 설정합니다


- **사용법**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

luarocks가 사용하는 프록시 설정을 해제합니다


- **사용법**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

현재 셸에서만 유효한 프록시를 설정합니다


- **사용법**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

현재 셸에서만 유효한 프록시 설정을 해제합니다


- **사용법**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

luarocks-admin을 사용하여 LuaRocks 저장소 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | 명령에 대한 도움말을 표시합니다. |
| [x luarocks admin completion](#x-luarocks-admin-completion) | 셸 자동 완성 스크립트를 출력합니다. |
| [x luarocks admin add](#x-luarocks-admin-add) | rock 또는 rockspec을 rocks 서버에 추가합니다. |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | 저장소용 매니페스트 파일을 컴파일합니다. |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | 원격 rocks 서버의 로컬 캐시를 새로 고칩니다. |
| [x luarocks admin remove](#x-luarocks-admin-remove) | rock 또는 rockspec을 rocks 서버에서 제거합니다. |


### x luarocks admin help

명령에 대한 도움말을 표시합니다.


- **사용법**:

```sh
x luarocks admin help
```

### x luarocks admin completion

셸 자동 완성 스크립트를 출력합니다.


- **사용법**:

```sh
x luarocks admin completion
```

### x luarocks admin add

rock 또는 rockspec을 rocks 서버에 추가합니다.


- **사용법**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

저장소용 매니페스트 파일을 컴파일합니다.


- **사용법**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

원격 rocks 서버의 로컬 캐시를 새로 고칩니다.


- **사용법**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

rock 또는 rockspec을 rocks 서버에서 제거합니다.


- **사용법**:

```sh
x luarocks admin remove
```

### x luarocks help

명령에 대한 도움말을 표시합니다.


- **사용법**:

```sh
x luarocks help
```

### x luarocks completion

셸 자동 완성 스크립트를 출력합니다.


- **사용법**:

```sh
x luarocks completion
```

### x luarocks build

rock을 빌드/컴파일합니다.


- **사용법**:

```sh
x luarocks build
```

### x luarocks config

LuaRocks 구성에 대한 정보를 조회합니다.


- **사용법**:

```sh
x luarocks config
```

### x luarocks doc

설치된 rock의 문서를 표시합니다.


- **사용법**:

```sh
x luarocks doc
```

### x luarocks download

rocks 서버에서 특정 rock 파일을 다운로드합니다.


- **사용법**:

```sh
x luarocks download
```

### x luarocks init

LuaRocks를 사용하여 Lua 프로젝트용 디렉터리를 초기화합니다.


- **사용법**:

```sh
x luarocks init
```

### x luarocks lint

rockspec의 구문을 검사합니다.


- **사용법**:

```sh
x luarocks lint
```

### x luarocks list

현재 설치된 rock을 나열합니다.


- **사용법**:

```sh
x luarocks list
```

### x luarocks make

rockspec을 사용하여 현재 디렉터리의 패키지를 컴파일합니다.


- **사용법**:

```sh
x luarocks make
```

### x luarocks new_version

rock의 새 버전에 대한 rockspec을 자동으로 작성합니다.


- **사용법**:

```sh
x luarocks new_version
```

### x luarocks pack

소스 또는 바이너리를 패키징하여 rock을 만듭니다.


- **사용법**:

```sh
x luarocks pack
```

### x luarocks path

현재 구성된 패키지 경로를 반환합니다.


- **사용법**:

```sh
x luarocks path
```

### x luarocks purge

트리에서 설치된 모든 rock을 제거합니다.


- **사용법**:

```sh
x luarocks purge
```

### x luarocks remove

rock을 제거합니다.


- **사용법**:

```sh
x luarocks remove
```

### x luarocks search

LuaRocks 서버를 조회합니다.


- **사용법**:

```sh
x luarocks search
```

### x luarocks show

설치된 rock에 대한 정보를 표시합니다.


- **사용법**:

```sh
x luarocks show
```

### x luarocks test

현재 디렉터리에서 테스트 스위트를 실행합니다.


- **사용법**:

```sh
x luarocks test
```

### x luarocks unpack

rock의 내용을 풀습니다.


- **사용법**:

```sh
x luarocks unpack
```

### x luarocks upload

rockspec을 공개 rocks 저장소에 업로드합니다.


- **사용법**:

```sh
x luarocks upload
```

### x luarocks which

주어진 모듈 이름에 해당하는 파일을 알려줍니다.


- **사용법**:

```sh
x luarocks which
```

### x luarocks write_rockspec

rockspec 파일의 템플릿을 작성합니다.


- **사용법**:

```sh
x luarocks write_rockspec
```