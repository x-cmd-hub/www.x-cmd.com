---
url: /pt-pt/mod/docker/alpine.md
---
# x docker alpine

Sandbox de aplicações baseada no Alpine


::: info Objetivos principais:
- Execução rápida de aplicações: Executar rapidamente quase 30.000 aplicações disponíveis no gestor de pacotes apk do Alpine, além de um grande número de aplicações de ecossistemas como Go, Rust, Node/Deno/Bun e pip. A primeira execução constrói uma imagem local a pedido, enquanto as execuções seguintes usam a cache, melhorando a eficiência.
- Sandbox de aplicações: Fornecer um ambiente de execução isolado, garantindo a segurança das aplicações e evitando impacto no sistema host.



Planos futuros:
- Adaptar-se a runtimes de contentores como o Podman
- Integrar de forma adequada ferramentas como x-cmd, pixi, asdf e pkgx para ampliar a funcionalidade
:::

::: tip
Esta funcionalidade está em fase de testes experimentais. Pode ser instável e sujeita a alterações significativas em versões futuras.
:::


## Exemplos

Executar typeinc para testar a tua velocidade e precisão de digitação

```sh
xd alp typeinc
```

Usa a ferramenta oficial gemini-cli da Google para interagir com o modelo Gemini pela linha de comandos

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e de roteamento de bing.com

```sh
xd alp asn -n bing.com
```

Analisar o estado de registo e a disponibilidade de vários domínios

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

Executar firework para apreciar bonitos fogos de artifício no terminal (usa cargo no contentor para obter e compilar a partir do projeto firework-rs)

```sh
xd alp cargo/firework-rs:firework
```

Passar por pipe a informação de caracteres ASCII em formato YAML para o yq processar

```sh
x ascii --yml | xd alp yq
```

## Utilização

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | Gerir imagens criadas por "x docker alpine" (imagens com o prefixo xal-) |
| [x docker alpine ps](#x-docker-alpine-ps) | Apresentar contentores criados por "x docker alpine" (os com prefixo xal-) |
| [x docker alpine fz](#x-docker-alpine-fz) | Interface interativa de gestão do Docker baseada no fzf, que permite acesso rápido a contentores e imagens |
| [x docker alpine snap](#x-docker-alpine-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente |


### x docker alpine image

Gerir imagens criadas por "x docker alpine" (imagens com o prefixo xal-)


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | Listar imagens |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker alpine image id](#x-docker-alpine-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker alpine image ls

Listar imagens


- **Utilização**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

Verificar se uma imagem Docker específica existe


- **Exemplos**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Utilização**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker alpine image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplos**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Utilização**:

```sh
x docker alpine|alp image|img id <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker alpine image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Utilização**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

Apresentar contentores criados por "x docker alpine" (os com prefixo xal-)


- **Utilização**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

Interface interativa de gestão do Docker baseada no fzf, que permite acesso rápido a contentores e imagens



::: tip
- ctrl-w: Alternar a quebra de linha na pré-visualização
- ctrl-r: Alterar o tamanho da pré-visualização ou ocultá-la
- ctrl-s/tab: Alternar a vista (imagens/contentores)
- enter: Abrir o menu de ações
:::


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker alpine fz img](#x-docker-alpine-fz-img) | Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect |


### x docker alpine fz img

Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover


- **Utilização**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect


- **Utilização**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente


- **Utilização**:

```sh
x docker alpine|alp snap <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
