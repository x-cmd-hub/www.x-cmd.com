---
url: /ko/mod/pkg/use.md
---
# x pkg use

지정된 패키지를 전역 환경에 설정합니다

## 예시

전역 환경에서 node를 사용하도록 설정

```sh
x pkg use node
```

전역 환경에서 go 1.17.13 버전, python pypy3.9-v7.3.9 버전, node v18.12.0 버전을 사용하도록 설정

```sh
x pkg use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

## 사용법

```sh
x pkg use [OPTIONS] [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 패키지와 버전, 형식: &lt;패키지 이름&gt;[=&lt;버전&gt;] |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pkg use --upgrade](#x-pkg-use-upgrade) | 전역 환경에서 사용되는 지정 패키지의 버전을 업그레이드하며 기본적으로 'default' 버전으로 업그레이드합니다 |


### x pkg use --upgrade

전역 환경에서 사용되는 지정 패키지의 버전을 업그레이드하며 기본적으로 'default' 버전으로 업그레이드합니다


- **예시**:

전역 환경에서 사용 중인 모든 패키지를 기본 버전으로 업그레이드

```sh
x pkg use --upgrade --all
```

전역 환경에서 사용 중인 jq, yq, fzf 패키지를 기본 버전으로 업그레이드

```sh
x pkg use --upgrade jq yq fzf
```

- **사용법**:

```sh
x pkg use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 패키지 및 버전, 형식: &lt;패키지_이름&gt;[=&lt;업그레이드할_버전&gt;] |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x pkg use --upgrade --all](#x-pkg-use-upgrade-all) | 전역 환경에서 사용되는 모든 패키지의 버전을 업그레이드합니다 |


### x pkg use --upgrade --all

전역 환경에서 사용되는 모든 패키지의 버전을 업그레이드합니다


- **사용법**:

```sh
x pkg use --upgrade --all
```