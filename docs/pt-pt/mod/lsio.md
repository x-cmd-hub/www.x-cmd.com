---
url: /pt-pt/mod/lsio.md
---
# x lsio

O LinuxServer.io é um projeto comunitário focado em fornecer imagens de contentor Docker de alta qualidade. As imagens disponibilizadas abrangem uma variedade de aplicações e ferramentas de servidor comuns, como nginx, ffmpeg e muito mais.

Este módulo foi concebido para ajudar os utilizadores a tirar melhor partido das imagens fornecidas pelo LinuxServer.io.

## Exemplos

Listar todas as imagens Docker fornecidas pela equipa do linuxserver.io.

```sh
x lsio ls
```

Obter o README.md da imagem linuxserver/code-server.

```sh
x lsio readme code-server
```

Gerar um ficheiro de modelo compose para a configuração da imagem linuxserver/nginx.

```sh
x lsio init nginx
```

Ativar o chat de IA de acordo com o conteúdo do ficheiro README.md da imagem linuxserver/ffmpeg.

```sh
x lsio chat ffmpeg
```

Pesquisar o conteúdo especificado no site linuxserver.io

```sh
x lsio : ffmpeg
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x lsio ls](/pt-pt/mod/lsio/ls.md) | Listar todas as imagens Docker fornecidas pelo linuxserver.io |
| [x lsio readme](/pt-pt/mod/lsio/readme.md) | Obter o README.md da imagem Docker linuxserver especificada |
| [x lsio init](/pt-pt/mod/lsio/init.md) | Gerar um ficheiro de modelo compose para construir uma imagem de configuração |
| [x lsio chat](/pt-pt/mod/lsio/chat.md) | Iniciar um chat de IA com base no conteúdo do ficheiro README.md da imagem |
| [x lsio ddgo](/pt-pt/mod/lsio/ddgo.md) | Pesquisar o conteúdo especificado no site linuxserver.io |
