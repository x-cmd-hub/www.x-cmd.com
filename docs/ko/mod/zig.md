---
url: /ko/mod/zig.md
---
# x zig

zig 명령 확장


::: tip
`x zig help` 를 실행하여 Zig 기본 명령의 도움말을 얻습니다
:::


## 예시

C 컴파일 초기화

```sh
x zig initcc
```

사용 가능한 zig 패키지 나열

```sh
x zig pm la
```

build.zig.zon 파일을 YAML 형식으로 출력

```sh
< build.zig.zon  x zig zon toyml
```

Zig 코드를 표준 형식으로 다시 포맷

```sh
x zig fmt path/to/file.zig
```

현재 디렉터리의 프로젝트 컴파일

```sh
x zig build
```
## v0.12 를 겨냥하다



이 모듈은 v0.12 를 염두에 두고 설계됐으며, 이전 버전에 대한 지원은 중단합니다. 이 결정에는 여러 요인이 작용했습니다:


- 실제로 써 본 결과(주로 Lua 와 LuaRocks 로 서드파티 라이브러리를 컴파일하고 설치하는 용도), v0.12 가 v0.11 에서 macOS 에서 발생하던 일부 컴파일 실패를 해결해 줍니다.
- zig v0.11 과 v0.12 사이에는 하위 명령어의 인터페이스 차이가 있다는 점을 기억해 두세요. zig 은 아직 빠른 반복을 거치고 있고, 현재 zig 사용자들은 빠르게 v0.12 로 옮길 가능성이 높기 때문에, 우리는 v0.12 를 설계 기준으로 명확히 택했습니다.
- 많은 zig 프로젝트가 안정 릴리스 대신 zig master 버전을 바로 쓰는 것을 관찰했습니다.
- Zig 0.12 자체도 수많은 새 기능을 도입했는데, 자세한 내용은 [zig pkg](/ko/pkg/zig.md) 에서 볼 수 있습니다.



모듈이 v0.12 를 염두에 두고 설계됐지만, x-cmd/pkg 는 여전히 v0.11 의 다운로드와 설치를 제공해 사용자가 끊김 없이 계속 쓸 수 있게 합니다:


```sh
x env use zig=v0.11.0
zig run hi.zig          # 사용법은 그대로 정상 동작
```



## 목표와 현재 상태



이 모듈은 아직 개발 초깃에 있으며, 현재 x-cmd 라이브러리를 활용해 zig 을 다음 세 가지 측면에서 보강하고 있습니다:


- Zig 코드를 빠르게 배포하고 실행하기:
  - 사용자는 `x hi.zig` 을 실행하기만 하면 Zig 파일을 실행할 수 있습니다.
  - hub 사용자는 hub 에 저장된 Zig 파일을 `x {username}:hi.zig` 로 바로 실행할 수 있습니다. hub 에 관해서는 [hub](https://hub.x-cmd.com) 을 참고하세요.
- Zig 로 C 컴파일러 환경 흉내 내기: `x zig initcc`.
- Zig 명령어의 시각화 강화:
  - `x zig zen`.
  - `x zig target`.



Zig 에 대한 이해가 깊어질수록 Zig 기능을 계속 보강해, Zig 개발자에게 더 나은 개발 경험을 제공하겠습니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | 일반적인 Zig 패키지 찾기 |
| [x zig zon](#x-zig-zon) | build.zig.zon 파일을 YAML 형식으로 출력 |
| [x zig target](#x-zig-target) | 사용 가능한 컴파일 대상 나열 |
| [x zig initcc](#x-zig-initcc) | C 컴파일 초기화 |
| [x zig zen](#x-zig-zen) | Zen of Zig를 출력하고 종료 |
| [x zig help](#x-zig-help) | zig 기본 명령의 도움말 출력 |
| [x zig build](#x-zig-build) | build.zig에서 프로젝트 빌드 |
| [x zig fetch](#x-zig-fetch) | 패키지를 글로벌 캐시에 복사하고 해시 출력 |
| [x zig init](#x-zig-init) | 현재 디렉터리에 Zig 패키지 초기화 |
| [x zig build-exe](#x-zig-build-exe) | 소스 파일 또는 오브젝트 파일에서 실행 파일 생성 |
| [x zig build-lib](#x-zig-build-lib) | 소스 파일 또는 오브젝트 파일에서 라이브러리 생성 |
| [x zig build-obj](#x-zig-build-obj) | 소스 파일 또는 오브젝트 파일에서 오브젝트 생성 |
| [x zig test](#x-zig-test) | 테스트 빌드를 생성하고 실행 |
| [x zig run](#x-zig-run) | 실행 파일을 생성하고 즉시 실행 |
| [x zig ast-check](#x-zig-ast-check) | 임의의 파일 집합에서 간단한 컴파일 오류 찾기 |
| [x zig fmt](#x-zig-fmt) | Zig 소스 코드를 표준 형식으로 다시 포맷 |
| [x zig reduce](#x-zig-reduce) | 버그 보고서 최소화 |
| [x zig translate-c](#x-zig-translate-c) | C 코드를 Zig 코드로 변환 |
| [x zig ar](#x-zig-ar) | Zig 를 드롭인 아카이브 도구로 사용 |
| [x zig cc](#x-zig-cc) | Zig 를 드롭인 C 컴파일러로 사용 |
| [x zig c++](#x-zig-c) | Zig 를 드롭인 C++ 컴파일러로 사용 |
| [x zig dlltool](#x-zig-dlltool) | Zig 를 드롭인 dlltool.exe 로 사용 |
| [x zig lib](#x-zig-lib) | Zig 를 드롭인 lib.exe 로 사용 |
| [x zig ranlib](#x-zig-ranlib) | Zig 를 드롭인 ranlib 으로 사용 |
| [x zig objcopy](#x-zig-objcopy) | Zig 를 드롭인 objcopy 로 사용 |
| [x zig rc](#x-zig-rc) | Zig 를 드롭인 rc.exe 로 사용 |
| [x zig env](#x-zig-env) | lib 경로, std 경로, 캐시 디렉터리 및 버전 출력 |
| [x zig std](#x-zig-std) | 브라우저에서 표준 라이브러리 문서 보기 |
| [x zig libc](#x-zig-libc) | 네이티브 libc 경로 파일을 표시하거나 검증 |
| [x zig version](#x-zig-version) | 버전 번호를 출력하고 종료 |


### x zig pm

일반적인 Zig 패키지 찾기


- **예시**:

사용 가능한 zig 패키지 나열

```sh
x zig pm la
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | 사용 가능한 패키지 나열 |
| [x zig pm ls](#x-zig-pm-ls) | 로컬 build.zig.zon 파일의 정보 보기 |
| [x zig pm info](#x-zig-pm-info) | 지정된 패키지의 정보 보기 |
| [x zig pm lsv](#x-zig-pm-lsv) | 지정된 패키지의 버전 정보 나열 |


### x zig pm la

사용 가능한 패키지 나열


- **사용법**:

```sh
x zig pm la [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-j`, `--json` | JSON 형식으로 출력 |
| `-c`, `--csv` | CSV 형식으로 출력 |
| `--app` | 대화형으로 모든 사용 가능한 패키지 목록 보기 |


### x zig pm ls

로컬 build.zig.zon 파일의 정보 보기


- **사용법**:

```sh
x zig pm ls
```

### x zig pm info

지정된 패키지의 정보 보기


- **사용법**:

```sh
x zig pm info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-j`, `--json` | JSON 형식으로 출력 |
| `-y`, `--yml` | YAML 형식으로 출력 |


### x zig pm lsv

지정된 패키지의 버전 정보 나열


- **사용법**:

```sh
x zig pm lsv
```

### x zig zon

build.zig.zon 파일을 YAML 형식으로 출력


- **예시**:

build.zig.zon 파일을 YAML 형식으로 출력

```sh
< build.zig.zon  x zig zon toyml
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | JSON 형식으로 변환 |
| [x zig zon toyml](#x-zig-zon-toyml) | YAML 형식으로 변환 |


### x zig zon tojson

JSON 형식으로 변환


- **사용법**:

```sh
x zig zon tojson
```

### x zig zon toyml

YAML 형식으로 변환


- **사용법**:

```sh
x zig zon toyml
```

### x zig target

사용 가능한 컴파일 대상 나열


- **사용법**:

```sh
x zig target|targets [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--nv` | 대화형 UI로 보기 |
| `--json` | JSON 형식으로 출력 |
| `--yml` | YML 형식으로 출력 |


### x zig initcc

C 컴파일 초기화


- **사용법**:

```sh
x zig initcc
```

### x zig zen

Zen of Zig를 출력하고 종료


- **사용법**:

```sh
x zig zen
```

### x zig help

zig 기본 명령의 도움말 출력


- **사용법**:

```sh
x zig help
```

### x zig build

build.zig에서 프로젝트 빌드


- **사용법**:

```sh
x zig build
```

### x zig fetch

패키지를 글로벌 캐시에 복사하고 해시 출력


- **사용법**:

```sh
x zig fetch|f
```

### x zig init

현재 디렉터리에 Zig 패키지 초기화


- **사용법**:

```sh
x zig init
```

### x zig build-exe

소스 파일 또는 오브젝트 파일에서 실행 파일 생성


- **사용법**:

```sh
x zig build-exe
```

### x zig build-lib

소스 파일 또는 오브젝트 파일에서 라이브러리 생성


- **사용법**:

```sh
x zig build-lib
```

### x zig build-obj

소스 파일 또는 오브젝트 파일에서 오브젝트 생성


- **사용법**:

```sh
x zig build-obj
```

### x zig test

테스트 빌드를 생성하고 실행


- **사용법**:

```sh
x zig test
```

### x zig run

실행 파일을 생성하고 즉시 실행


- **사용법**:

```sh
x zig run
```

### x zig ast-check

임의의 파일 집합에서 간단한 컴파일 오류 찾기


- **사용법**:

```sh
x zig ast-check
```

### x zig fmt

Zig 소스 코드를 표준 형식으로 다시 포맷


- **사용법**:

```sh
x zig fmt
```

### x zig reduce

버그 보고서 최소화


- **사용법**:

```sh
x zig reduce
```

### x zig translate-c

C 코드를 Zig 코드로 변환


- **사용법**:

```sh
x zig translate-c
```

### x zig ar

Zig 를 드롭인 아카이브 도구로 사용


- **사용법**:

```sh
x zig ar
```

### x zig cc

Zig 를 드롭인 C 컴파일러로 사용


- **사용법**:

```sh
x zig cc
```

### x zig c++

Zig 를 드롭인 C++ 컴파일러로 사용


- **사용법**:

```sh
x zig c++
```

### x zig dlltool

Zig 를 드롭인 dlltool.exe 로 사용


- **사용법**:

```sh
x zig dlltool
```

### x zig lib

Zig 를 드롭인 lib.exe 로 사용


- **사용법**:

```sh
x zig lib
```

### x zig ranlib

Zig 를 드롭인 ranlib 으로 사용


- **사용법**:

```sh
x zig ranlib
```

### x zig objcopy

Zig 를 드롭인 objcopy 로 사용


- **사용법**:

```sh
x zig objcopy
```

### x zig rc

Zig 를 드롭인 rc.exe 로 사용


- **사용법**:

```sh
x zig rc
```

### x zig env

lib 경로, std 경로, 캐시 디렉터리 및 버전 출력


- **사용법**:

```sh
x zig env
```

### x zig std

브라우저에서 표준 라이브러리 문서 보기


- **사용법**:

```sh
x zig std
```

### x zig libc

네이티브 libc 경로 파일을 표시하거나 검증


- **사용법**:

```sh
x zig libc
```

### x zig version

버전 번호를 출력하고 종료


- **사용법**:

```sh
x zig version
```