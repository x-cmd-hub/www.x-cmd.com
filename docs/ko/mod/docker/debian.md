---
url: /ko/mod/docker/debian.md
---
# x docker debian

Debian 기반 애플리케이션 샌드박스


::: tip
이 기능은 실험적 테스트 단계에 있습니다. 불안정할 수 있으며 향후 버전에서 큰 변경이 있을 수 있습니다.
:::


## 예시

typeinc을 실행하여 타이핑 속도와 정확도를 테스트

```sh
xd deb typeinc
```

Google의 공식 gemini-cli 도구를 사용하여 명령줄에서 Gemini 모델과 상호작용

```sh
xd deb --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

bing.com의 ASN 및 라우팅 정보 조회

```sh
xd deb asn -n bing.com
```

여러 도메인의 등록 상태와 사용 가능 여부 분석

```sh
xd deb tldx x-cmd.com github.com xcmd-test.com
```

firework을 실행해 터미널에서 아름다운 불꽃놀이를 감상 (컨테이너에서 cargo를 사용해 firework-rs 프로젝트를 가져와 빌드)

```sh
xd deb cargo/firework-rs:firework
```

ASCII 문자 정보를 YAML 형식으로 yq에 파이프하여 처리

```sh
x ascii --yml | xd deb yq
```

## 사용법

```sh
x docker debian|deb [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소프트웨어에서 사용할 수 있는 명령 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x docker debian image](#x-docker-debian-image) | "x docker debian"로 생성된 이미지 관리 (xde- 접두사 이미지) |
| [x docker debian ps](#x-docker-debian-ps) | "x docker debian"로 생성된 컨테이너 보기 (xde- 접두사 컨테이너) |
| [x docker debian fz](#x-docker-debian-fz) | fzf 기반의 대화형 Docker 관리 인터페이스로 컨테이너와 이미지에 빠르게 접근할 수 있습니다 |
| [x docker debian snap](#x-docker-debian-snap) | 지정된 패키지를 실행합니다. 이미지가 로컬에 없으면 자동으로 빌드됩니다 |


### x docker debian image

"x docker debian"로 생성된 이미지 관리 (xde- 접두사 이미지)


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x docker debian image ls](#x-docker-debian-image-ls) | 이미지 목록 |
| [x docker debian image exist](#x-docker-debian-image-exist) | 지정된 Docker 이미지가 존재하는지 확인 |
| [x docker debian image id](#x-docker-debian-image-id) | 지정된 Docker 이미지의 이미지 ID 가져오기 |
| [x docker debian image lsid](#x-docker-debian-image-lsid) | 로컬의 모든 Docker 이미지의 이미지 ID 목록 |


### x docker debian image ls

이미지 목록


- **사용법**:

```sh
x docker debian|deb image|img ls
```

### x docker debian image exist

지정된 Docker 이미지가 존재하는지 확인


- **예시**:

이미지 "alpine:latest" 이 존재하는지 확인

```sh
x docker image exist alpine:latest
```

- **사용법**:

```sh
x docker debian|deb image|img exist <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 이름(예: alpine:latest). 태그를 지정하지 않으면 기본값은 "latest"입니다. |


### x docker debian image id

지정된 Docker 이미지의 이미지 ID 가져오기


- **예시**:

이미지 alpine:latest 의 ID 가져오기

```sh
x docker image id alpine:latest
```

- **사용법**:

```sh
x docker debian|deb image|img id <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 이름(예: alpine:latest). 태그를 지정하지 않으면 기본값은 "latest"입니다. |


### x docker debian image lsid

로컬의 모든 Docker 이미지의 이미지 ID 목록


- **사용법**:

```sh
x docker debian|deb image|img lsid
```

### x docker debian ps

"x docker debian"로 생성된 컨테이너 보기 (xde- 접두사 컨테이너)


- **사용법**:

```sh
x docker debian|deb ps
```

### x docker debian fz

fzf 기반의 대화형 Docker 관리 인터페이스로 컨테이너와 이미지에 빠르게 접근할 수 있습니다



::: tip
- ctrl-w: 미리보기의 줄바꿈 전환
- ctrl-r: 미리보기 크기 변경 또는 숨기기
- ctrl-s/tab: 보기 전환(이미지/컨테이너)
- enter: 작업 메뉴 열기
:::


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x docker debian fz img](#x-docker-debian-fz-img) | 로컬 Docker 이미지를 대화형으로 탐색하고 선택하여 실행이나 제거 등의 작업을 수행합니다 |
| [x docker debian fz ps](#x-docker-debian-fz-ps) | 실행 중인 컨테이너를 대화형으로 나열하고 exec, stop, inspect 같은 일반 작업 수행 |


### x docker debian fz img

로컬 Docker 이미지를 대화형으로 탐색하고 선택하여 실행이나 제거 등의 작업을 수행합니다


- **사용법**:

```sh
x docker debian|deb fz img
```

### x docker debian fz ps

실행 중인 컨테이너를 대화형으로 나열하고 exec, stop, inspect 같은 일반 작업 수행


- **사용법**:

```sh
x docker debian|deb fz ps
```

### x docker debian snap

지정된 패키지를 실행합니다. 이미지가 로컬에 없으면 자동으로 빌드됩니다


- **사용법**:

```sh
x docker debian|deb snap <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소프트웨어에서 사용할 수 있는 명령 |
