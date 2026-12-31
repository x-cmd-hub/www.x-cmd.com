---
url: /pt-br/mod/docker/kali.md
---
# x docker kali

Sandbox de aplicativos baseado no Kali


::: tip
Este recurso está em fase de testes experimentais. Pode ser instável e sujeito a alterações significativas em versões futuras.
:::


## Exemplo

Executar o typeinc para testar sua velocidade e precisão de digitação

```sh
xd kal typeinc
```

Usar a ferramenta oficial gemini-cli do Google para interagir com o modelo Gemini pela linha de comando

```sh
xd kal --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e roteamento de bing.com

```sh
xd kal asn -n bing.com
```

Analisar o status de registro e a disponibilidade de vários domínios

```sh
xd kal tldx x-cmd.com github.com xcmd-test.com
```

Executar o firework para apreciar fogos de artifício bonitos no terminal (usa cargo no contêiner para buscar e compilar a partir do projeto firework-rs)

```sh
xd kal cargo/firework-rs:firework
```

Canalizar as informações de caracteres ASCII no formato YAML para yq para processamento

```sh
x ascii --yml | xd kal yq
```

## Uso

```sh
x docker kali|kal [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker kali image](#x-docker-kali-image) | Gerenciar as imagens criadas por "x docker kali" (imagens com o prefixo xka-) |
| [x docker kali ps](#x-docker-kali-ps) | Ver os contêineres criados por "x docker kali" (os com prefixo xka-) |
| [x docker kali fz](#x-docker-kali-fz) | Interface interativa de gerenciamento do Docker baseada em fzf, permitindo acesso rápido a contêineres e imagens |
| [x docker kali snap](#x-docker-kali-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente |


### x docker kali image

Gerenciar as imagens criadas por "x docker kali" (imagens com o prefixo xka-)


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker kali image ls](#x-docker-kali-image-ls) | Listar imagens |
| [x docker kali image exist](#x-docker-kali-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker kali image id](#x-docker-kali-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker kali image lsid](#x-docker-kali-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker kali image ls

Listar imagens


- **Uso**:

```sh
x docker kali|kal image|img ls
```

### x docker kali image exist

Verificar se uma imagem Docker específica existe


- **Exemplo**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker kali|kal image|img exist <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker kali image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplo**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker kali|kal image|img id <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker kali image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Uso**:

```sh
x docker kali|kal image|img lsid
```

### x docker kali ps

Ver os contêineres criados por "x docker kali" (os com prefixo xka-)


- **Uso**:

```sh
x docker kali|kal ps
```

### x docker kali fz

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
| [x docker kali fz img](#x-docker-kali-fz-img) | Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker kali fz ps](#x-docker-kali-fz-ps) | Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect |


### x docker kali fz img

Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover


- **Uso**:

```sh
x docker kali|kal fz img
```

### x docker kali fz ps

Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect


- **Uso**:

```sh
x docker kali|kal fz ps
```

### x docker kali snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, ela será construída automaticamente


- **Uso**:

```sh
x docker kali|kal snap <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
