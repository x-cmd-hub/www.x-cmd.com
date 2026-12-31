---
url: /pt-br/mod/docker/debian.md
---
# x docker debian

Sandbox de aplicativos baseado no Debian


::: tip
Este recurso está em fase de testes experimentais. Pode ser instável e sujeito a alterações significativas em versões futuras.
:::


## Exemplo

Executar o typeinc para testar sua velocidade e precisão de digitação

```sh
xd deb typeinc
```

Usar a ferramenta oficial gemini-cli do Google para interagir com o modelo Gemini pela linha de comando

```sh
xd deb --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e roteamento de bing.com

```sh
xd deb asn -n bing.com
```

Analisar o status de registro e a disponibilidade de vários domínios

```sh
xd deb tldx x-cmd.com github.com xcmd-test.com
```

Executar o firework para apreciar fogos de artifício bonitos no terminal (usa cargo no contêiner para buscar e compilar a partir do projeto firework-rs)

```sh
xd deb cargo/firework-rs:firework
```

Canalizar as informações de caracteres ASCII no formato YAML para yq para processamento

```sh
x ascii --yml | xd deb yq
```

## Uso

```sh
x docker debian|deb [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker debian image](#x-docker-debian-image) | Gerenciar as imagens criadas por "x docker debian" (imagens com o prefixo xde-) |
| [x docker debian ps](#x-docker-debian-ps) | Ver os contêineres criados por "x docker debian" (os com prefixo xde-) |
| [x docker debian fz](#x-docker-debian-fz) | Interface interativa de gerenciamento do Docker baseada em fzf, permitindo acesso rápido a contêineres e imagens |
| [x docker debian snap](#x-docker-debian-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente |


### x docker debian image

Gerenciar as imagens criadas por "x docker debian" (imagens com o prefixo xde-)


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker debian image ls](#x-docker-debian-image-ls) | Listar imagens |
| [x docker debian image exist](#x-docker-debian-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker debian image id](#x-docker-debian-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker debian image lsid](#x-docker-debian-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker debian image ls

Listar imagens


- **Uso**:

```sh
x docker debian|deb image|img ls
```

### x docker debian image exist

Verificar se uma imagem Docker específica existe


- **Exemplo**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker debian|deb image|img exist <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker debian image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplo**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker debian|deb image|img id <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker debian image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Uso**:

```sh
x docker debian|deb image|img lsid
```

### x docker debian ps

Ver os contêineres criados por "x docker debian" (os com prefixo xde-)


- **Uso**:

```sh
x docker debian|deb ps
```

### x docker debian fz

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
| [x docker debian fz img](#x-docker-debian-fz-img) | Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker debian fz ps](#x-docker-debian-fz-ps) | Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect |


### x docker debian fz img

Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover


- **Uso**:

```sh
x docker debian|deb fz img
```

### x docker debian fz ps

Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect


- **Uso**:

```sh
x docker debian|deb fz ps
```

### x docker debian snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente


- **Uso**:

```sh
x docker debian|deb snap <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
