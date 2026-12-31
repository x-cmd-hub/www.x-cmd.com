---
url: /pt-br/mod/docker.md
---
# x docker

Um wrapper dos comandos nativos do Docker baseado no x-cmd, oferecendo interfaces interativas e comandos abreviados para simplificar o gerenciamento de contêineres e imagens e melhorar os fluxos de trabalho de desenvolvedores e DevOps.


::: tip
O ambiente interativo tem um alias padrão definido como `alias xd='x docker'`
:::


## Exemplo

Baixar a imagem ubuntu do ECR

```sh
x docker ecpull ubuntu
```

Iniciar um novo contêiner e instalar o x-cmd, mas o arquivo rc não será alterado; o x-cmd não é iniciado por padrão, você precisa executar `x-cmd` manualmente

```sh
x docker run -x [OPTIONS] <IMAGE>
```

Instalar x-cmd em um contêiner em execução e executar o comando; ele tentará alterar o arquivo rc

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

Interface interativa de gerenciamento do Docker baseada no fzf, permitindo acesso rápido a contêineres e imagens

```sh
xd fz
```

Baixar a imagem alpine do ECR

```sh
x docker ecpull alpine
```

Executar typeinc para testar sua velocidade e precisão de digitação

```sh
xd alp typeinc
```

Consultar as informações de ASN e de roteamento do bing.com

```sh
xd alp asn -n bing.com
```

Encaminhar a saída ASCII como fluxo YAML para o yq em execução dentro de um contêiner

```sh
x ascii --yml | xd alp yq
```

## Uso

```sh
x docker [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende o subcomando ou as opções do `docker` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker lz](/pt-br/mod/docker/lz.md) | Gerenciar contêineres, imagens, redes e mais pela TUI do lazydocker |
| [x docker fz](/pt-br/mod/docker/fz.md) | Interface interativa de gerenciamento do Docker baseada no fzf, permitindo acesso rápido a contêineres e imagens |
| [x docker alpine](/pt-br/mod/docker/alpine.md) | Sandbox de aplicativos baseado no Alpine |
| [x docker ubuntu](/pt-br/mod/docker/ubuntu.md) | Sandbox de aplicativos baseado no Ubuntu |
| [x docker kali](/pt-br/mod/docker/kali.md) | Sandbox de aplicativos baseado no Kali |
| [x docker debian](/pt-br/mod/docker/debian.md) | Sandbox de aplicativos baseado no Debian |
| [x docker fedora](/pt-br/mod/docker/fedora.md) | Sandbox de aplicativos baseado no Fedora |
| [x docker daemon](/pt-br/mod/docker/daemon.md) | Gerencia o daemon do Docker, permitindo configurar proxies, fontes de registro e reinicializações. |
| [x docker mirror](/pt-br/mod/docker/mirror.md) | Configurar o espelho padrão e baixar imagens desta fonte ou de uma fonte especificada |
| [x docker setup](/pt-br/mod/docker/setup.md) | Injetar x-cmd em um contêiner Docker |
| [x docker refit](/pt-br/mod/docker/refit.md) | Reconstruir a imagem Docker especificada |
| [x docker snap](/pt-br/mod/docker/snap.md) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente |
| [x docker snapx](/pt-br/mod/docker/snapx.md) | Entrar interativamente em um contêiner especificado e executar um comando. |
| [x docker image](/pt-br/mod/docker/image.md) | Gerenciar imagens |
| [x docker images](/pt-br/mod/docker/images.md) | Listar imagens |
| [x docker ecpull](/pt-br/mod/docker/ecpull.md) | Baixar as imagens base do Docker do Amazon ECR |
| [x docker container](/pt-br/mod/docker/container.md) | Gerenciar contêineres |
| [x docker ps](/pt-br/mod/docker/ps.md) | Listar contêineres |
| [x docker run](/pt-br/mod/docker/run.md) | Criar e executar um novo contêiner a partir de uma imagem |
| [x docker exec](/pt-br/mod/docker/exec.md) | Executar um comando em um contêiner em execução |
| [x docker network](/pt-br/mod/docker/network.md) | Gerenciar redes |
| [x docker info](/pt-br/mod/docker/info.md) | Exibir informações de todo o sistema |
| [x docker init](/pt-br/mod/docker/init.md) | Inicializar a configuração do módulo Docker por meio de prompts interativos |
| [x docker cfg](/pt-br/mod/docker/cfg.md) | Gerenciar arquivos de configuração e preferências relacionadas ao módulo Docker |
| [x docker cur](/pt-br/mod/docker/cur.md) | Gerenciar os valores padrão da sessão atual do Docker |
