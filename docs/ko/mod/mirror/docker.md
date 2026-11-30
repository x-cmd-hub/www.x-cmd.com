---
url: /ko/mod/mirror/docker.md
---
# x mirror docker

docker 용 docker 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror docker pull](#x-mirror-docker-pull) | Docker 데몬을 수정하지 않고 이미지 소스에서 이미지를 다운로드하는 방법을 제공합니다. |
| [x mirror docker set](#x-mirror-docker-set) | 이미지 pull 의 기본 미러를 설정한다 |
| [x mirror docker unset](#x-mirror-docker-unset) | 미러 설정을 해제한다 |
| [x mirror docker get](#x-mirror-docker-get) | 현재 설정된 기본 미러를 조회한다 |


### x mirror docker pull

Docker 데몬을 수정하지 않고 이미지 소스에서 이미지를 다운로드하는 방법을 제공합니다.



::: info 원리: 먼저 미러 사이트에서 이미지를 다운로드한 다음 태그를 변경합니다 (예: codeberg.org/x-cmd/alpine:latest 를 다운로드한 뒤 alpine:latest 로 변경).
Docker 프록시와 이미지 소스를 변경해야 한다면 `x docker daemon proxy` 또는 `x docker daemon mirror` 를 사용할 수 있습니다.
:::


- **예시**:

codeberg.org/x-cmd 에서 kali-rolling:latest 이미지를 가져온다

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

Docker 미러를 https://docker.m.daocloud.io 로 설정한다

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

"docker.m.daocloud.io" 를 `x docker mirror pull` 의 기본 미러로 설정한다. 이 설정은 `x docker mirror pull` 에만 영향을 준다

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **사용법**:

```sh
x mirror docker pull [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 경로 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | 미러 URL |


### x mirror docker set

이미지 pull 의 기본 미러를 설정한다


- **사용법**:

```sh
x mirror docker set
```

### x mirror docker unset

미러 설정을 해제한다


- **사용법**:

```sh
x mirror docker unset
```

### x mirror docker get

현재 설정된 기본 미러를 조회한다


- **사용법**:

```sh
x mirror docker get
```