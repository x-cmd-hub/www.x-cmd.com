---
url: /ko/mod/lua.md
---
# x lua

Lua 개발 경험을 개선하는 모듈로, Lua 프로젝트 개발에 필요한 일반적인 함수를 추가합니다

## 예시

Lua 코드 실행

```sh
x lua ./hi.lua
```

Lua 프로젝트 초기화

```sh
x lua init
```

lua-cjson 모듈 설치 (luarocks 사용)

```sh
x lua i lua-cjson
```

Lua 코드 검사

```sh
x lua check ./hi.lua
```
## 소개



`x lua`는 Lua 개발 경험을 개선하는 것을 목표로 하는 모듈입니다. Windows, Linux, macOS 같은 플랫폼과 호환되며, Lua 프로젝트 초기화, Lua 확장 내려받기와 설치, Lua 코드 문법 검사, Lua 코드 포맷팅 등 Lua 프로젝트에 자주 필요한 기능을 제공합니다.



## x lua가 사용하는 Lua 버전



`x lua`는 기본적으로 사용자가 현재 쓰고 있는 Lua 버전을 사용합니다. 사용자 환경에 Lua가 없다면 `x lua` 모듈은 x-cmd 팀이 컴파일한 [x-cmd pkg 시스템이 제공하는 Lua](https://x-cmd.com/pkg/lua)(버전 5.4.6)를 설치하고 호출합니다. x-cmd 팀이 Lua를 컴파일하는 과정은 주로 [LuaBinaries](https://luabinaries.sourceforge.net/)와 [Homebrew](https://brew.sh/)의 방식을 따릅니다. Lua 커뮤니티와 일관되게 유지하려는 것입니다.



## x-cmd의 LUA_PATH와 LUA_CPATH 고려 사항


1. `LUA_PATH`에는 우선순위가 높은 순서대로 다음과 같이 6단계 디렉터리가 설정됩니다:
   - `./`: Lua가 실행되는 현재 디렉터리.
   - `./lua_modules/`: 현재 Lua 프로젝트의 Lua 모듈 디렉터리.
   - `$LUA_PATH_WS/`: Lua 워크스페이스 디렉터리. 사용자가 지정하지 않으면 기본값은 비어 있습니다.
   - `$HOME/.luarocks/share/lua/`: luarocks의 전역 Lua 모듈 디렉터리.
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: x-cmd Lua 모듈의 Lua 모듈 디렉터리.
   - `;;`: 원래 LUA_PATH의 기본 경로.


2. `LUA_CPATH`에는 우선순위가 높은 순서대로 다음과 같이 5단계 디렉터리가 설정됩니다:
   - `./`: Lua가 실행되는 현재 디렉터리.
   - `./lua_modules/`: 현재 Lua 프로젝트의 Lua lib 디렉터리.
   - `$LUA_PATH_WS/`: Lua 워크스페이스 디렉터리. 사용자가 지정하지 않으면 기본값은 비어 있습니다.
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: luarocks의 전역 Lua lib 디렉터리.
   - `usr/local/lib/lua/$LUA_version/`: 시스템 Lua lib 저장 디렉터리.


3. `.so`, `.dll`, `.dylib` 파일에 대해서는 `LUA_CPATH`를 추가로 조정했습니다:
   - Linux 플랫폼에서는 Lua가 `LUA_CPATH`로 설정한 5단계 디렉터리의 `.so` 파일을 찾을 수 있습니다.
   - macOS 플랫폼에서는 Lua가 `LUA_CPATH`로 설정한 5단계 디렉터리의 `.so`와 `.dylib` 파일을 찾을 수 있습니다.
   - Windows 플랫폼에서는 Lua가 `LUA_CPATH`로 설정한 5단계 디렉터리의 `.dll` 파일을 찾을 수 있습니다.



## x lua의 개발 진행 상황



x-cmd 팀이 진행하는 `x lua` 모듈 개발은 초기 단계이며, 더 나은 방법을 계속 찾아가고 있습니다. 현재 구현된 기능(Lua 프로젝트 초기화, Lua 모듈 내려받기와 설치, Lua 코드 문법 검사 등)은 주로 `x luarocks` 모듈과 서드파티 Lua 확장에 의존합니다.

## 사용법

```sh
x lua [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | Lua 스크립트 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | Lua 인터프리터 실행 |
| [x lua --luac](#x-lua-luac) | Lua 코드 컴파일 |
| [x lua init](#x-lua-init) | Lua 프로젝트 초기화 |
| [x lua install](#x-lua-install) | Lua 모듈 설치 (luarocks 사용) |
| [x lua check](#x-lua-check) | Lua 코드 문법 형식 검사 |
| [x lua format](#x-lua-format) | Lua 코드 서식 지정 |
| [x lua static](#x-lua-static) | Lua 코드를 단일 바이너리로 컴파일 |


### x lua --exec

Lua 인터프리터 실행


- **사용법**:

```sh
x lua --exec|run <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Lua 스크립트 |


### x lua --luac

Lua 코드 컴파일


- **사용법**:

```sh
x lua --luac|c <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Lua 스크립트 |


### x lua init

Lua 프로젝트 초기화


- **사용법**:

```sh
x lua init
```

### x lua install

Lua 모듈 설치 (luarocks 사용)


- **사용법**:

```sh
x lua install|i <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Lua 모듈 |


### x lua check

Lua 코드 문법 형식 검사


- **사용법**:

```sh
x lua check <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Lua 스크립트 |


### x lua format

Lua 코드 서식 지정


- **사용법**:

```sh
x lua format <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Lua 스크립트 |


### x lua static

Lua 코드를 단일 바이너리로 컴파일


- **사용법**:

```sh
x lua static <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Lua 스크립트 |
