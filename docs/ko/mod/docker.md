---
url: /ko/mod/docker.md
---
# x docker

네이티브 Docker 명령을 x-cmd로 감싸 대화형 UI와 단축 명령을 제공하여 컨테이너와 이미지 관리를 단순화하고 개발자 및 DevOps 워크플로를 개선합니다.


::: tip
대화형 환경에는 기본 별칭 `alias xd='x docker'`가 설정되어 있습니다
:::


## 예시

ECR에서 ubuntu 이미지를 가져오기

```sh
x docker ecpull ubuntu
```

새 컨테이너를 시작하고 x-cmd를 설치하지만 rc 파일은 변경되지 않으며, 기본적으로 x-cmd가 시작되지 않으므로 `x-cmd`를 직접 실행해야 합니다

```sh
x docker run -x [OPTIONS] <IMAGE>
```

실행 중인 컨테이너에 x-cmd를 설치하고 명령을 실행합니다. rc 파일 변경을 시도합니다

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

fzf 기반의 대화형 Docker 관리 인터페이스로 컨테이너와 이미지에 빠르게 접근할 수 있습니다

```sh
xd fz
```

ECR에서 alpine 이미지를 가져오기

```sh
x docker ecpull alpine
```

typeinc를 실행하여 타이핑 속도와 정확도를 테스트합니다

```sh
xd alp typeinc
```

bing.com의 ASN 및 라우팅 정보를 조회합니다

```sh
xd alp asn -n bing.com
```

ASCII 출력을 YAML 스트림으로 컨테이너 안에서 실행 중인 yq에 파이프합니다

```sh
x ascii --yml | xd alp yq
```

## 사용법

```sh
x docker [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `docker` 하위 명령이나 옵션을 확장 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x docker lz](/ko/mod/docker/lz.md) | lazydocker TUI를 통해 Docker 컨테이너, 이미지, 네트워크 등을 관리 |
| [x docker fz](/ko/mod/docker/fz.md) | fzf 기반의 대화형 Docker 관리 인터페이스로 컨테이너와 이미지에 빠르게 접근할 수 있습니다 |
| [x docker alpine](/ko/mod/docker/alpine.md) | Alpine 기반 애플리케이션 샌드박스 |
| [x docker ubuntu](/ko/mod/docker/ubuntu.md) | Ubuntu 기반 애플리케이션 샌드박스 |
| [x docker kali](/ko/mod/docker/kali.md) | Kali 기반 애플리케이션 샌드박스 |
| [x docker debian](/ko/mod/docker/debian.md) | Debian 기반 애플리케이션 샌드박스 |
| [x docker fedora](/ko/mod/docker/fedora.md) | Fedora 기반 애플리케이션 샌드박스 |
| [x docker daemon](/ko/mod/docker/daemon.md) | Docker 데몬을 관리하며 프록시, 레지스트리 소스 및 재시작을 설정할 수 있습니다. |
| [x docker mirror](/ko/mod/docker/mirror.md) | 기본 미러를 구성하고 이 소스 또는 지정한 소스에서 이미지를 가져옵니다 |
| [x docker setup](/ko/mod/docker/setup.md) | Docker 컨테이너에 x-cmd를 주입 |
| [x docker refit](/ko/mod/docker/refit.md) | 지정된 Docker 이미지를 다시 빌드 |
| [x docker snap](/ko/mod/docker/snap.md) | 지정된 패키지를 실행합니다. 이미지가 로컬에 없으면 자동으로 빌드됩니다 |
| [x docker snapx](/ko/mod/docker/snapx.md) | 지정된 컨테이너에 대화형으로 들어가 명령을 실행합니다. |
| [x docker image](/ko/mod/docker/image.md) | 이미지 관리 |
| [x docker images](/ko/mod/docker/images.md) | 이미지 목록 보기 |
| [x docker ecpull](/ko/mod/docker/ecpull.md) | Amazon ECR에서 Docker 기본 이미지를 가져오기 |
| [x docker container](/ko/mod/docker/container.md) | 컨테이너 관리 |
| [x docker ps](/ko/mod/docker/ps.md) | 컨테이너 목록 보기 |
| [x docker run](/ko/mod/docker/run.md) | 이미지에서 새 컨테이너를 생성하고 실행 |
| [x docker exec](/ko/mod/docker/exec.md) | 실행 중인 컨테이너에서 명령 실행 |
| [x docker network](/ko/mod/docker/network.md) | 네트워크 관리 |
| [x docker info](/ko/mod/docker/info.md) | 시스템 전체 정보 표시 |
| [x docker init](/ko/mod/docker/init.md) | 대화형 프롬프트로 Docker 모듈 설정을 초기화 |
| [x docker cfg](/ko/mod/docker/cfg.md) | Docker 모듈 관련 설정 파일 및 환경설정 관리 |
| [x docker cur](/ko/mod/docker/cur.md) | 현재 Docker 세션의 기본값 관리 |
