---
url: /ko/mod/docker/refit.md
---
# x docker refit

지정된 Docker 이미지를 다시 빌드

## 예시

Alpine 이미지를 기반으로, 빌드 시 `apk add jq` 명령을 실행하는 'alpine-with-jq' 라는 이름의 로컬 이미지를 생성합니다.

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

Alpine 이미지를 기반으로, 빌드 시 `prepare.sh` 스크립트를 실행하는 'alpine-with-jq' 라는 이름의 로컬 이미지를 생성합니다.

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

Ubuntu 이미지를 기반으로, 빌드 시 `apt install -y nodejs` 명령을 실행하는 'ubuntu-with-nodejs' 라는 이름의 로컬 이미지를 생성합니다.

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## 사용법

```sh
x docker refit
```