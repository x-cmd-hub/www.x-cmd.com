---
url: /mod/lsio.md
---
# x lsio

LinuxServer.io is a community project focused on providing high-quality Docker container images. The images it offers cover a variety of common server applications and tools, such as nginx, ffmpeg, and more.

This module is designed to help users better utilize the images provided by LinuxServer.io.

## Examples

List all docker images provided by the linuxserver.io team.

```sh
x lsio ls
```

Get the README.md of the linuxserver/code-server image.

```sh
x lsio readme code-server
```

Generate a compose template file for the linuxserver/nginx image configuration.

```sh
x lsio init nginx
```

Enable AI chat according to the README.md file content of the linuxserver/ffmpeg image.

```sh
x lsio chat ffmpeg
```

Search the linuxserver.io website for the specified content

```sh
x lsio : ffmpeg
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lsio ls](/mod/lsio/ls.md) | List all docker images provided by the linuxserver.io |
| [x lsio readme](/mod/lsio/readme.md) | Get the README.md of the specified linuxserver docker image |
| [x lsio init](/mod/lsio/init.md) | Generate a compose template file for building a configuration image |
| [x lsio chat](/mod/lsio/chat.md) | Start AI chat based on the content of the mirror's README.md file |
| [x lsio ddgo](/mod/lsio/ddgo.md) | Search the linuxserver.io website for the specified content |
