---
url: /pt-br/mod/docker/fedora.md
---
# x docker fedora

Sandbox de aplicativos baseado no Fedora


::: tip
Este recurso está em fase de testes experimentais. Pode ser instável e sujeito a alterações significativas em versões futuras.
:::


## Exemplo

Executar o typeinc para testar sua velocidade e precisão de digitação

```sh
xd fed typeinc
```

Usar a ferramenta oficial gemini-cli do Google para interagir com o modelo Gemini pela linha de comando

```sh
xd fed --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e roteamento de bing.com

```sh
xd fed asn -n bing.com
```

Analisar o status de registro e a disponibilidade de vários domínios

```sh
xd fed tldx x-cmd.com github.com xcmd-test.com
```

Executar o firework para apreciar fogos de artifício bonitos no terminal (usa cargo no contêiner para buscar e compilar a partir do projeto firework-rs)

```sh
xd fed cargo/firework-rs:firework
```

Canalizar as informações de caracteres ASCII no formato YAML para yq para processamento

```sh
x ascii --yml | xd fed yq
```

## Uso

```sh
x docker fedora|fed [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker fedora image](#x-docker-fedora-image) | Gerenciar as imagens criadas por "x docker fedora" (imagens com o prefixo xfe-) |
| [x docker fedora ps](#x-docker-fedora-ps) | Ver os contêineres criados por "x docker fedora" (os com prefixo xfe-) |
| [x docker fedora fz](#x-docker-fedora-fz) | Interface interativa de gerenciamento do Docker baseada em fzf, permitindo acesso rápido a contêineres e imagens |
| [x docker fedora snap](#x-docker-fedora-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente |


### x docker fedora image

Gerenciar as imagens criadas por "x docker fedora" (imagens com o prefixo xfe-)


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker fedora image ls](#x-docker-fedora-image-ls) | Listar imagens |
| [x docker fedora image exist](#x-docker-fedora-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker fedora image id](#x-docker-fedora-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker fedora image lsid](#x-docker-fedora-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker fedora image ls

Listar imagens


- **Uso**:

```sh
x docker fedora|fed image|img ls
```

### x docker fedora image exist

Verificar se uma imagem Docker específica existe


- **Exemplo**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker fedora|fed image|img exist <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker fedora image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplo**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker fedora|fed image|img id <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker fedora image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Uso**:

```sh
x docker fedora|fed image|img lsid
```

### x docker fedora ps

Ver os contêineres criados por "x docker fedora" (os com prefixo xfe-)


- **Uso**:

```sh
x docker fedora|fed ps
```

### x docker fedora fz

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
| [x docker fedora fz img](#x-docker-fedora-fz-img) | Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker fedora fz ps](#x-docker-fedora-fz-ps) | Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect |


### x docker fedora fz img

Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover


- **Uso**:

```sh
x docker fedora|fed fz img
```

### x docker fedora fz ps

Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect


- **Uso**:

```sh
x docker fedora|fed fz ps
```

### x docker fedora snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente


- **Uso**:

```sh
x docker fedora|fed snap <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
