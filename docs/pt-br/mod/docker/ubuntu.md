---
url: /pt-br/mod/docker/ubuntu.md
---
# x docker ubuntu

Sandbox de aplicativos baseado no Ubuntu


::: tip
Este recurso está em fase de testes experimentais. Pode ser instável e sujeito a alterações significativas em versões futuras.
:::


## Exemplo

Executar o typeinc para testar sua velocidade e precisão de digitação

```sh
xd ubu typeinc
```

Usar a ferramenta oficial gemini-cli do Google para interagir com o modelo Gemini pela linha de comando

```sh
xd ubu --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e roteamento de bing.com

```sh
xd ubu asn -n bing.com
```

Analisar o status de registro e a disponibilidade de vários domínios

```sh
xd ubu tldx x-cmd.com github.com xcmd-test.com
```

Executar o firework para apreciar fogos de artifício bonitos no terminal (usa cargo no contêiner para buscar e compilar a partir do projeto firework-rs)

```sh
xd ubu cargo/firework-rs:firework
```

Canalizar as informações de caracteres ASCII no formato YAML para yq para processamento

```sh
x ascii --yml | xd ubu yq
```

## Uso

```sh
x docker ubuntu|ubu [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker ubuntu image](#x-docker-ubuntu-image) | Gerenciar as imagens criadas por "x docker ubuntu" (imagens com o prefixo xub-) |
| [x docker ubuntu ps](#x-docker-ubuntu-ps) | Ver os contêineres criados por "x docker ubuntu" (os com prefixo xub-) |
| [x docker ubuntu fz](#x-docker-ubuntu-fz) | Interface interativa de gerenciamento do Docker baseada em fzf, permitindo acesso rápido a contêineres e imagens |
| [x docker ubuntu snap](#x-docker-ubuntu-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente |


### x docker ubuntu image

Gerenciar as imagens criadas por "x docker ubuntu" (imagens com o prefixo xub-)


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker ubuntu image ls](#x-docker-ubuntu-image-ls) | Listar imagens |
| [x docker ubuntu image exist](#x-docker-ubuntu-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker ubuntu image id](#x-docker-ubuntu-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker ubuntu image lsid](#x-docker-ubuntu-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker ubuntu image ls

Listar imagens


- **Uso**:

```sh
x docker ubuntu|ubu image|img ls
```

### x docker ubuntu image exist

Verificar se uma imagem Docker específica existe


- **Exemplo**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker ubuntu|ubu image|img exist <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker ubuntu image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplo**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker ubuntu|ubu image|img id <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker ubuntu image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Uso**:

```sh
x docker ubuntu|ubu image|img lsid
```

### x docker ubuntu ps

Ver os contêineres criados por "x docker ubuntu" (os com prefixo xub-)


- **Uso**:

```sh
x docker ubuntu|ubu ps
```

### x docker ubuntu fz

Interface interativa de gerenciamento do Docker baseada em fzf, permitindo acesso rápido a contêineres e imagens



::: tip
- ctrl-w: Alternar a quebra de linha na visualização
- ctrl-r: Alterar o tamanho da visualização ou ocultá-la
- ctrl-s/tab: Alternar a visão (imagens/contêineres)
- enter: Abrir o menu de ações
:::


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker ubuntu fz img](#x-docker-ubuntu-fz-img) | Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker ubuntu fz ps](#x-docker-ubuntu-fz-ps) | Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect |


### x docker ubuntu fz img

Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover


- **Uso**:

```sh
x docker ubuntu|ubu fz img
```

### x docker ubuntu fz ps

Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect


- **Uso**:

```sh
x docker ubuntu|ubu fz ps
```

### x docker ubuntu snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente


- **Uso**:

```sh
x docker ubuntu|ubu snap <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
