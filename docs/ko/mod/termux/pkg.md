---
url: /ko/mod/termux/pkg.md
---
# x termux pkg

Termux pkg 명령의 강화 버전.

## 예시

설치할 패키지를 대화형으로 검색하고 선택합니다. x termux pkg --fz 실행과 같습니다

```sh
x termux pkg
```

termux pkg로 vim 설치

```sh
x termux pkg install vim
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | 소프트웨어 소스를 관리하고 전환합니다. termux-change-repo 명령과 같습니다 |
| [x termux pkg snap](#x-termux-pkg-snap) | Termux 에 없는 패키지를 자동으로 설치하고 원하는 명령을 실행합니다. 수동 설치 없이 빠르게 명령을 실행할 때 유용합니다. |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | apt 캐시에서 오래된 패키지를 모두 제거합니다 |
| [x termux pkg clean](#x-termux-pkg-clean) | apt 캐시에서 모든 패키지를 제거합니다 |
| [x termux pkg files](#x-termux-pkg-files) | 패키지가 설치한 모든 파일을 표시합니다 |
| [x termux pkg install](#x-termux-pkg-install) | 지정된 패키지를 설치합니다 |
| [x termux pkg list-all](#x-termux-pkg-list-all) | 저장소에서 사용할 수 있는 모든 패키지를 나열합니다 |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | 설치된 패키지를 나열합니다 |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | 지정된 설치 패키지를 최신 버전으로 다시 설치합니다 |
| [x termux pkg search](#x-termux-pkg-search) | 쿼리로 패키지 검색 (예: 이름 또는 설명 일부) |
| [x termux pkg show](#x-termux-pkg-show) | 의존성 같은 기본 메타데이터를 표시합니다 |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | 지정된 패키지를 제거합니다. 구성 파일은 그대로 유지됩니다 |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | 설치된 모든 패키지를 최신 버전으로 업그레이드합니다 |
| [x termux pkg update](#x-termux-pkg-update) | 설정된 저장소에서 apt 데이터베이스를 업데이트합니다 |
| [x termux pkg help](#x-termux-pkg-help) | pkg 명령의 도움말 정보를 표시합니다 |


### x termux pkg mirror

소프트웨어 소스를 관리하고 전환합니다. termux-change-repo 명령과 같습니다


- **사용법**:

```sh
x termux pkg mirror
```

### x termux pkg snap

Termux 에 없는 패키지를 자동으로 설치하고 원하는 명령을 실행합니다. 수동 설치 없이 빠르게 명령을 실행할 때 유용합니다.


- **사용법**:

```sh
x termux pkg snap <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 원하는 명령 |


### x termux pkg autoclean

apt 캐시에서 오래된 패키지를 모두 제거합니다


- **사용법**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

apt 캐시에서 모든 패키지를 제거합니다


- **사용법**:

```sh
x termux pkg clean
```

### x termux pkg files

패키지가 설치한 모든 파일을 표시합니다


- **사용법**:

```sh
x termux pkg files <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 |


### x termux pkg install

지정된 패키지를 설치합니다


- **사용법**:

```sh
x termux pkg install|i <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 |


### x termux pkg list-all

저장소에서 사용할 수 있는 모든 패키지를 나열합니다


- **사용법**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

설치된 패키지를 나열합니다


- **사용법**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

지정된 설치 패키지를 최신 버전으로 다시 설치합니다


- **사용법**:

```sh
x termux pkg reinstall <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 |


### x termux pkg search

쿼리로 패키지 검색 (예: 이름 또는 설명 일부)


- **사용법**:

```sh
x termux pkg search <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 쿼리 |


### x termux pkg show

의존성 같은 기본 메타데이터를 표시합니다


- **사용법**:

```sh
x termux pkg show <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 |


### x termux pkg uninstall

지정된 패키지를 제거합니다. 구성 파일은 그대로 유지됩니다


- **사용법**:

```sh
x termux pkg uninstall <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 |


### x termux pkg upgrade

설치된 모든 패키지를 최신 버전으로 업그레이드합니다


- **사용법**:

```sh
x termux pkg upgrade
```

### x termux pkg update

설정된 저장소에서 apt 데이터베이스를 업데이트합니다


- **사용법**:

```sh
x termux pkg update
```

### x termux pkg help

pkg 명령의 도움말 정보를 표시합니다


- **사용법**:

```sh
x termux pkg help
```