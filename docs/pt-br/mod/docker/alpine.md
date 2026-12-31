---
url: /pt-br/mod/docker/alpine.md
---
# x docker alpine

Sandbox de aplicativos baseado no Alpine


::: info Objetivos principais:
- Execução rápida de aplicativos: Executar rapidamente quase 30.000 aplicativos disponíveis no gerenciador de pacotes apk do Alpine, além de um grande número de aplicativos de ecossistemas como Go, Rust, Node/Deno/Bun e pip. A primeira execução constrói uma imagem local sob demanda, enquanto as execuções seguintes usam o cache, melhorando a eficiência.
- Sandbox de aplicativos: Fornecer um ambiente de execução isolado, garantindo a segurança dos aplicativos e evitando impacto no sistema host.



Planos futuros:
- Adaptar-se a runtimes de contêiner como Podman
- Integrar ferramentas como x-cmd, pixi, asdf e pkgx de forma adequada para ampliar a funcionalidade
:::

::: tip
Este recurso está em fase de testes experimentais. Pode ser instável e sujeito a alterações significativas em versões futuras.
:::


## Exemplo

Executar typeinc para testar sua velocidade e precisão de digitação

```sh
xd alp typeinc
```

Use a ferramenta oficial gemini-cli do Google para interagir com o modelo Gemini pela linha de comando

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e de roteamento de bing.com

```sh
xd alp asn -n bing.com
```

Analisar o status de registro e a disponibilidade de vários domínios

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

Executar firework para apreciar fogos de artifício bonitos no terminal (usa cargo no contêiner para obter e compilar a partir do projeto firework-rs)

```sh
xd alp cargo/firework-rs:firework
```

Pipe da informação de caracteres ASCII em formato YAML para o yq processar

```sh
x ascii --yml | xd alp yq
```

## Uso

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | Gerenciar imagens criadas por "x docker alpine" (imagens com o prefixo xal-) |
| [x docker alpine ps](#x-docker-alpine-ps) | Exibir contêineres criados por "x docker alpine" (os com prefixo xal-) |
| [x docker alpine fz](#x-docker-alpine-fz) | Interface interativa de gerenciamento do Docker com base no fzf, permitindo acesso rápido a contêineres e imagens |
| [x docker alpine snap](#x-docker-alpine-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente |


### x docker alpine image

Gerenciar imagens criadas por "x docker alpine" (imagens com o prefixo xal-)


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | Listar imagens |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker alpine image id](#x-docker-alpine-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker alpine image ls

Listar imagens


- **Uso**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

Verificar se uma imagem Docker específica existe


- **Exemplo**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker alpine image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplo**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker alpine|alp image|img id <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker alpine image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Uso**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

Exibir contêineres criados por "x docker alpine" (os com prefixo xal-)


- **Uso**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

Interface interativa de gerenciamento do Docker com base no fzf, permitindo acesso rápido a contêineres e imagens



::: tip
- ctrl-w: Alternar a quebra de linha na visualização
- ctrl-r: Alterar o tamanho da visualização ou ocultá-la
- ctrl-s/tab: Alternar a visão (imagens/contêineres)
- enter: Abrir o menu de ações
:::


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker alpine fz img](#x-docker-alpine-fz-img) | Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect |


### x docker alpine fz img

Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover


- **Uso**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect


- **Uso**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente


- **Uso**:

```sh
x docker alpine|alp snap <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
