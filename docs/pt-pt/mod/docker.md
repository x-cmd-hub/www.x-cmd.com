---
url: /pt-pt/mod/docker.md
---
# x docker

Um wrapper dos comandos nativos do Docker baseado no x-cmd, que oferece interfaces interativas e comandos abreviados para simplificar a gestão de contentores e imagens e melhorar os fluxos de trabalho de programadores e DevOps.


::: tip
O ambiente interativo tem um alias predefinido como `alias xd='x docker'`
:::


## Exemplos

Descarregar a imagem ubuntu do ECR

```sh
x docker ecpull ubuntu
```

Iniciar um novo contentor e instalar o x-cmd, mas o ficheiro rc não será alterado; o x-cmd não é iniciado por defeito, precisas de executar `x-cmd` manualmente

```sh
x docker run -x [OPTIONS] <IMAGE>
```

Instalar x-cmd num contentor em execução e executar o comando; vai tentar alterar o ficheiro rc

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

Interface interativa de gestão do Docker baseada no fzf, que permite acesso rápido a contentores e imagens

```sh
xd fz
```

Descarregar a imagem alpine do ECR

```sh
x docker ecpull alpine
```

Executar typeinc para testar a tua velocidade e precisão de digitação

```sh
xd alp typeinc
```

Consultar as informações de ASN e de roteamento do bing.com

```sh
xd alp asn -n bing.com
```

Encaminhar a saída ASCII como fluxo YAML para o yq em execução dentro de um contentor

```sh
x ascii --yml | xd alp yq
```

## Utilização

```sh
x docker [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende o subcomando ou as opções do `docker` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker lz](/pt-pt/mod/docker/lz.md) | Gerir contentores, imagens, redes e mais através da TUI do lazydocker |
| [x docker fz](/pt-pt/mod/docker/fz.md) | Interface interativa de gestão do Docker baseada no fzf, que permite acesso rápido a contentores e imagens |
| [x docker alpine](/pt-pt/mod/docker/alpine.md) | Sandbox de aplicações baseada no Alpine |
| [x docker ubuntu](/pt-pt/mod/docker/ubuntu.md) | Sandbox de aplicações baseada no Ubuntu |
| [x docker kali](/pt-pt/mod/docker/kali.md) | Sandbox de aplicações baseada no Kali |
| [x docker debian](/pt-pt/mod/docker/debian.md) | Sandbox de aplicações baseada no Debian |
| [x docker fedora](/pt-pt/mod/docker/fedora.md) | Sandbox de aplicações baseada no Fedora |
| [x docker daemon](/pt-pt/mod/docker/daemon.md) | Gere o daemon do Docker, permitindo configurar proxies, fontes de registo e reinícios. |
| [x docker mirror](/pt-pt/mod/docker/mirror.md) | Configurar o espelho predefinido e descarregar imagens desta fonte ou de uma fonte especificada |
| [x docker setup](/pt-pt/mod/docker/setup.md) | Injetar x-cmd num contentor Docker |
| [x docker refit](/pt-pt/mod/docker/refit.md) | Reconstruir a imagem Docker especificada |
| [x docker snap](/pt-pt/mod/docker/snap.md) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente |
| [x docker snapx](/pt-pt/mod/docker/snapx.md) | Entrar interativamente num contentor especificado e executar um comando. |
| [x docker image](/pt-pt/mod/docker/image.md) | Gerir imagens |
| [x docker images](/pt-pt/mod/docker/images.md) | Listar imagens |
| [x docker ecpull](/pt-pt/mod/docker/ecpull.md) | Descarregar as imagens base do Docker do Amazon ECR |
| [x docker container](/pt-pt/mod/docker/container.md) | Gerir contentores |
| [x docker ps](/pt-pt/mod/docker/ps.md) | Listar contentores |
| [x docker run](/pt-pt/mod/docker/run.md) | Criar e executar um novo contentor a partir de uma imagem |
| [x docker exec](/pt-pt/mod/docker/exec.md) | Executar um comando num contentor em execução |
| [x docker network](/pt-pt/mod/docker/network.md) | Gerir redes |
| [x docker info](/pt-pt/mod/docker/info.md) | Apresentar informações de todo o sistema |
| [x docker init](/pt-pt/mod/docker/init.md) | Inicializar a configuração do módulo Docker através de prompts interativos |
| [x docker cfg](/pt-pt/mod/docker/cfg.md) | Gerir ficheiros de configuração e preferências relacionadas com o módulo Docker |
| [x docker cur](/pt-pt/mod/docker/cur.md) | Gerir os valores predefinidos da sessão atual do Docker |
