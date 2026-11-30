---
url: /ko/mod/docker/daemon.md
---
# x docker daemon

Docker 데몬을 관리하며 프록시, 레지스트리 소스 및 재시작을 설정할 수 있습니다.


::: info
이 명령은 docker 데몬을 구성하기 위해 /etc/docker/daemon.json 파일을 수정하므로 sudo 모듈을 사용하여 실행합니다.
:::


## 예시

docker 미러를 "https://docker.m.daocloud.io"(으)로 설정

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

설정된 미러 보기

```sh
x docker daemon mirror info
```

데몬 프록시를 127.0.0.1:7070(으)로 설정

```sh
x docker daemon proxy set 127.0.0.1:7070
```

데몬 프록시 해제

```sh
x docker daemon proxy unset
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | 이 모듈은 `/etc/docker/daemon.json` 파일을 편집하여 레지스트리 소스를 변경하며, 적용하려면 재시작이 필요합니다. |
| [x docker daemon proxy](#x-docker-daemon-proxy) | docker 데몬 프록시 설정 관리 |
| [x docker daemon restart](#x-docker-daemon-restart) | Docker 데몬 재시작은 위험한 작업이며, 실행 중이거나 일시 중지된 컨테이너가 모두 중지됩니다. |


### x docker daemon mirror

이 모듈은 `/etc/docker/daemon.json` 파일을 편집하여 레지스트리 소스를 변경하며, 적용하려면 재시작이 필요합니다.


- **예시**:

docker 미러를 "https://docker.m.daocloud.io" 로 설정

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

미러 해제

```sh
x docker daemon mirror unset
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | 미러 설정 |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | 미러 해제 |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | 설정된 미러 보기 |


### x docker daemon mirror set

미러 설정


- **예시**:

docker 미러를 "https://docker.m.daocloud.io" 로 설정

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **사용법**:

```sh
x docker daemon|d mirror set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 경로 |


### x docker daemon mirror unset

미러 해제


- **사용법**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

설정된 미러 보기


- **사용법**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

docker 데몬 프록시 설정 관리


- **예시**:

daemon 프록시를 127.0.0.1:7070 으로 설정

```sh
x docker daemon proxy set 127.0.0.1:7070
```

daemon 프록시 해제

```sh
x docker daemon proxy unset
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | daemon 프록시 설정 |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | daemon 프록시 해제 |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | daemon 프록시 설정 보기 |


### x docker daemon proxy set

daemon 프록시 설정


- **예시**:

daemon 프록시를 127.0.0.1:7070 으로 설정

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **사용법**:

```sh
x docker daemon|d proxy set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 프록시 경로 |


### x docker daemon proxy unset

daemon 프록시 해제


- **사용법**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

daemon 프록시 설정 보기


- **사용법**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

Docker 데몬 재시작은 위험한 작업이며, 실행 중이거나 일시 중지된 컨테이너가 모두 중지됩니다.


- **사용법**:

```sh
x docker daemon|d restart
```