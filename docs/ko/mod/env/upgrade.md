---
url: /ko/mod/env/upgrade.md
---
# x env upgrade

사용자 환경의 패키지를 'default' 버전으로 업그레이드합니다. `x pkg upgrade` 기반입니다.

## 예시

사용자 환경에서 사용 중인 모든 패키지를 기본 버전으로 업그레이드한다

```sh
x env upgrade --all
```

사용자 환경에서 사용 중인 jq, yq, fzf 패키지를 기본 버전으로 업그레이드한다

```sh
x env upgrade jq yq fzf
```

## 사용법

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 패키지 및 버전, 형식: &lt;패키지_이름&gt;[=&lt;업그레이드할_버전&gt;] |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x env upgrade --all](#x-env-upgrade-all) | 전역 환경에서 사용되는 모든 패키지의 버전을 업그레이드합니다 |


### x env upgrade --all

전역 환경에서 사용되는 모든 패키지의 버전을 업그레이드합니다


- **사용법**:

```sh
x env upgrade --all
```