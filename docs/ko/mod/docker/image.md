---
url: /ko/mod/docker/image.md
---
# x docker image

이미지 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | 이미지 목록 |
| [x docker image exist](#x-docker-image-exist) | 지정된 Docker 이미지가 존재하는지 확인 |
| [x docker image id](#x-docker-image-id) | 지정된 Docker 이미지의 이미지 ID 가져오기 |
| [x docker image lsid](#x-docker-image-lsid) | 로컬의 모든 Docker 이미지의 이미지 ID 목록 |


### x docker image ls

이미지 목록


- **사용법**:

```sh
x docker image|img ls
```

### x docker image exist

지정된 Docker 이미지가 존재하는지 확인


- **예시**:

이미지 "alpine:latest" 이 존재하는지 확인

```sh
x docker image exist alpine:latest
```

- **사용법**:

```sh
x docker image|img exist <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 이름(예: alpine:latest). 태그를 지정하지 않으면 기본값은 "latest"입니다. |


### x docker image id

지정된 Docker 이미지의 이미지 ID 가져오기


- **예시**:

이미지 alpine:latest 의 ID 가져오기

```sh
x docker image id alpine:latest
```

- **사용법**:

```sh
x docker image|img id <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 이름(예: alpine:latest). 태그를 지정하지 않으면 기본값은 "latest"입니다. |


### x docker image lsid

로컬의 모든 Docker 이미지의 이미지 ID 목록


- **사용법**:

```sh
x docker image|img lsid
```