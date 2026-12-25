---
url: /pt-pt/mod/docker/ubuntu.md
---
# x docker ubuntu

Sandbox de aplicações baseada no Ubuntu


::: tip
Esta funcionalidade está em fase de testes experimentais. Pode ser instável e sujeita a alterações significativas em versões futuras.
:::


## Exemplos

Executar o typeinc para testar a tua velocidade e precisão de digitação

```sh
xd ubu typeinc
```

Usar a ferramenta oficial gemini-cli da Google para interagir com o modelo Gemini pela linha de comandos

```sh
xd ubu --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e encaminhamento de bing.com

```sh
xd ubu asn -n bing.com
```

Analisar o estado de registo e a disponibilidade de vários domínios

```sh
xd ubu tldx x-cmd.com github.com xcmd-test.com
```

Executar o firework para apreciar bonitos fogos de artifício no terminal (usa cargo no contentor para obter e compilar a partir do projeto firework-rs)

```sh
xd ubu cargo/firework-rs:firework
```

Canalizar as informações de caracteres ASCII no formato YAML para o yq processar

```sh
x ascii --yml | xd ubu yq
```

## Utilização

```sh
x docker ubuntu|ubu [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker ubuntu image](#x-docker-ubuntu-image) | Gerir as imagens criadas por "x docker ubuntu" (imagens com o prefixo xub-) |
| [x docker ubuntu ps](#x-docker-ubuntu-ps) | Ver os contentores criados por "x docker ubuntu" (os com prefixo xub-) |
| [x docker ubuntu fz](#x-docker-ubuntu-fz) | Interface interativa de gestão do Docker baseada em fzf, que permite acesso rápido a contentores e imagens |
| [x docker ubuntu snap](#x-docker-ubuntu-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente |


### x docker ubuntu image

Gerir as imagens criadas por "x docker ubuntu" (imagens com o prefixo xub-)


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker ubuntu image ls](#x-docker-ubuntu-image-ls) | Listar imagens |
| [x docker ubuntu image exist](#x-docker-ubuntu-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker ubuntu image id](#x-docker-ubuntu-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker ubuntu image lsid](#x-docker-ubuntu-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker ubuntu image ls

Listar imagens


- **Utilização**:

```sh
x docker ubuntu|ubu image|img ls
```

### x docker ubuntu image exist

Verificar se uma imagem Docker específica existe


- **Exemplos**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Utilização**:

```sh
x docker ubuntu|ubu image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker ubuntu image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplos**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Utilização**:

```sh
x docker ubuntu|ubu image|img id <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker ubuntu image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Utilização**:

```sh
x docker ubuntu|ubu image|img lsid
```

### x docker ubuntu ps

Ver os contentores criados por "x docker ubuntu" (os com prefixo xub-)


- **Utilização**:

```sh
x docker ubuntu|ubu ps
```

### x docker ubuntu fz

Interface interativa de gestão do Docker baseada em fzf, que permite acesso rápido a contentores e imagens



::: tip
- ctrl-w: Alternar a quebra de linha na pré-visualização
- ctrl-r: Alterar o tamanho da pré-visualização ou ocultá-la
- ctrl-s/tab: Alternar a vista (imagens/contentores)
- enter: Abrir o menu de ações
:::


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker ubuntu fz img](#x-docker-ubuntu-fz-img) | Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker ubuntu fz ps](#x-docker-ubuntu-fz-ps) | Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect |


### x docker ubuntu fz img

Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover


- **Utilização**:

```sh
x docker ubuntu|ubu fz img
```

### x docker ubuntu fz ps

Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect


- **Utilização**:

```sh
x docker ubuntu|ubu fz ps
```

### x docker ubuntu snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente


- **Utilização**:

```sh
x docker ubuntu|ubu snap <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
