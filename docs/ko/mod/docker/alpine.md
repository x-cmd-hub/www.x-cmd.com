---
url: /ko/mod/docker/alpine.md
---
# x docker alpine

Alpine 기반 애플리케이션 샌드박스


::: info 주요 목표:
- 애플리케이션 빠른 실행: Alpine apk 패키 관리자의 거의 3만 개 애플리케이션과 Go, Rust, Node/Deno/Bun, pip 등 생태계의 방대한 애플리케이션을 빠르게 실행합니다. 첫 실행 시 필요에 따라 로컬 이미지를 빌드하고, 이후 실행에서는 캐시를 사용하여 효율을 높입니다.
- 애플리케이션 샌드박스: 격리된 실행 환경을 제공하여 애플리케이션의 보안을 보장하고 호스트 시스템에 영향을 주지 않도록 합니다.



향후 계획:
- Podman과 같은 컨테이너 런타임에 적응
- x-cmd, pixi, adsf, pkgx 등의 도구를 적절한 방식으로 통합하여 기능 확장
:::

::: tip
이 기능은 실험적 테스트 단계에 있으며, 불안정할 수 있고 향후 릴리스에서 큰 변경이 있을 수 있습니다.
:::


## 예시

typeinc를 실행하여 타이핑 속도와 정확도를 테스트

```sh
xd alp typeinc
```

Google의 공식 gemini-cli 도구로 명령줄에서 Gemini 모델과 상호작용

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

bing.com의 ASN 및 라우팅 정보 조회

```sh
xd alp asn -n bing.com
```

여러 도메인의 등록 상태와 가용성 분석

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

firework를 실행해 터미널에서 아름다운 불꽃놀이를 감상 (컨테이너에서 cargo로 firework-rs 프로젝트 소스를 가져와 빌드)

```sh
xd alp cargo/firework-rs:firework
```

ASCII 문자 정보를 YAML 형식으로 yq에 파이프하여 처리

```sh
x ascii --yml | xd alp yq
```

## 사용법

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소프트웨어에서 사용할 수 있는 명령 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | "x docker alpine"로 생성된 이미지 관리 (xal- 접두사 이미지) |
| [x docker alpine ps](#x-docker-alpine-ps) | "x docker alpine"로 만든 컨테이너 보기 (xal- 접두사 컨테이너) |
| [x docker alpine fz](#x-docker-alpine-fz) | fzf 기반 대화형 Docker 관리 인터페이스로 컨테이너와 이미지에 빠르게 접근 |
| [x docker alpine snap](#x-docker-alpine-snap) | 지정된 패키지를 실행합니다. 이미지가 로컬에 없으면 자동으로 빌드됩니다 |


### x docker alpine image

"x docker alpine"로 생성된 이미지 관리 (xal- 접두사 이미지)


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | 이미지 목록 |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | 지정된 Docker 이미지가 존재하는지 확인 |
| [x docker alpine image id](#x-docker-alpine-image-id) | 지정된 Docker 이미지의 이미지 ID 가져오기 |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | 로컬의 모든 Docker 이미지의 이미지 ID 목록 |


### x docker alpine image ls

이미지 목록


- **사용법**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

지정된 Docker 이미지가 존재하는지 확인


- **예시**:

이미지 "alpine:latest" 이 존재하는지 확인

```sh
x docker image exist alpine:latest
```

- **사용법**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 이름(예: alpine:latest). 태그를 지정하지 않으면 기본값은 "latest"입니다. |


### x docker alpine image id

지정된 Docker 이미지의 이미지 ID 가져오기


- **예시**:

이미지 alpine:latest 의 ID 가져오기

```sh
x docker image id alpine:latest
```

- **사용법**:

```sh
x docker alpine|alp image|img id <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 이름(예: alpine:latest). 태그를 지정하지 않으면 기본값은 "latest"입니다. |


### x docker alpine image lsid

로컬의 모든 Docker 이미지의 이미지 ID 목록


- **사용법**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

"x docker alpine"로 만든 컨테이너 보기 (xal- 접두사 컨테이너)


- **사용법**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

fzf 기반 대화형 Docker 관리 인터페이스로 컨테이너와 이미지에 빠르게 접근



::: tip
- ctrl-w: 미리보기의 줄바꿈 전환
- ctrl-r: 미리보기 크기 변경 또는 숨기기
- ctrl-s/tab: 보기 전환(이미지/컨테이너)
- enter: 작업 메뉴 열기
:::


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x docker alpine fz img](#x-docker-alpine-fz-img) | 로컬 Docker 이미지를 대화형으로 탐색하고 선택하여 실행이나 제거 등의 작업을 수행합니다 |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | 실행 중인 컨테이너를 대화형으로 나열하고 exec, stop, inspect 같은 일반 작업 수행 |


### x docker alpine fz img

로컬 Docker 이미지를 대화형으로 탐색하고 선택하여 실행이나 제거 등의 작업을 수행합니다


- **사용법**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

실행 중인 컨테이너를 대화형으로 나열하고 exec, stop, inspect 같은 일반 작업 수행


- **사용법**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

지정된 패키지를 실행합니다. 이미지가 로컬에 없으면 자동으로 빌드됩니다


- **사용법**:

```sh
x docker alpine|alp snap <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소프트웨어에서 사용할 수 있는 명령 |
