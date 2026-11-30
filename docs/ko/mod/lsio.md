---
url: /ko/mod/lsio.md
---
# x lsio

LinuxServer.io는 고품질 Docker 컨테이너 이미지를 제공하는 데 중점을 둔 커뮤니티 프로젝트입니다. 제공하는 이미지는 nginx, ffmpeg 등 다양한 일반 서버 애플리케이션과 도구를 포괄합니다.

이 모듈은 사용자가 LinuxServer.io가 제공하는 이미지를 더 잘 활용할 수 있도록 설계되었습니다.

## 예시

linuxserver.io 팀에서 제공하는 모든 Docker 이미지를 나열한다.

```sh
x lsio ls
```

linuxserver/code-server 이미지의 README.md를 가져온다.

```sh
x lsio readme code-server
```

linuxserver/nginx 이미지의 설정에 필요한 compose 템플릿 파일을 생성한다.

```sh
x lsio init nginx
```

linuxserver/ffmpeg 이미지의 README.md 파일 내용에 따라 AI 채팅을 활성화한다.

```sh
x lsio chat ffmpeg
```

linuxserver.io 웹사이트에서 지정된 내용을 검색한다

```sh
x lsio : ffmpeg
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x lsio ls](/ko/mod/lsio/ls.md) | linuxserver.io에서 제공하는 모든 Docker 이미지를 나열한다 |
| [x lsio readme](/ko/mod/lsio/readme.md) | 지정한 linuxserver Docker 이미지의 README.md를 가져온다 |
| [x lsio init](/ko/mod/lsio/init.md) | 설정 이미지를 빌드하기 위한 compose 템플릿 파일을 생성한다 |
| [x lsio chat](/ko/mod/lsio/chat.md) | 이미지의 README.md 파일 내용을 바탕으로 AI 채팅을 시작한다 |
| [x lsio ddgo](/ko/mod/lsio/ddgo.md) | linuxserver.io 웹사이트에서 지정된 내용을 검색한다 |
