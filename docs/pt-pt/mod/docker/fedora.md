---
url: /pt-pt/mod/docker/fedora.md
---
# x docker fedora

Sandbox de aplicações baseada no Fedora


::: tip
Esta funcionalidade está em fase de testes experimentais. Pode ser instável e sujeita a alterações significativas em versões futuras.
:::


## Exemplos

Executar o typeinc para testar a tua velocidade e precisão de digitação

```sh
xd fed typeinc
```

Usar a ferramenta oficial gemini-cli da Google para interagir com o modelo Gemini pela linha de comandos

```sh
xd fed --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e encaminhamento de bing.com

```sh
xd fed asn -n bing.com
```

Analisar o estado de registo e a disponibilidade de vários domínios

```sh
xd fed tldx x-cmd.com github.com xcmd-test.com
```

Executar o firework para apreciar bonitos fogos de artifício no terminal (usa cargo no contentor para obter e compilar a partir do projeto firework-rs)

```sh
xd fed cargo/firework-rs:firework
```

Canalizar as informações de caracteres ASCII no formato YAML para o yq processar

```sh
x ascii --yml | xd fed yq
```

## Utilização

```sh
x docker fedora|fed [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker fedora image](#x-docker-fedora-image) | Gerir as imagens criadas por "x docker fedora" (imagens com o prefixo xfe-) |
| [x docker fedora ps](#x-docker-fedora-ps) | Ver os contentores criados por "x docker fedora" (os com prefixo xfe-) |
| [x docker fedora fz](#x-docker-fedora-fz) | Interface interativa de gestão do Docker baseada em fzf, que permite acesso rápido a contentores e imagens |
| [x docker fedora snap](#x-docker-fedora-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente |


### x docker fedora image

Gerir as imagens criadas por "x docker fedora" (imagens com o prefixo xfe-)


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker fedora image ls](#x-docker-fedora-image-ls) | Listar imagens |
| [x docker fedora image exist](#x-docker-fedora-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker fedora image id](#x-docker-fedora-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker fedora image lsid](#x-docker-fedora-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker fedora image ls

Listar imagens


- **Utilização**:

```sh
x docker fedora|fed image|img ls
```

### x docker fedora image exist

Verificar se uma imagem Docker específica existe


- **Exemplos**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Utilização**:

```sh
x docker fedora|fed image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker fedora image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplos**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Utilização**:

```sh
x docker fedora|fed image|img id <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker fedora image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Utilização**:

```sh
x docker fedora|fed image|img lsid
```

### x docker fedora ps

Ver os contentores criados por "x docker fedora" (os com prefixo xfe-)


- **Utilização**:

```sh
x docker fedora|fed ps
```

### x docker fedora fz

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
| [x docker fedora fz img](#x-docker-fedora-fz-img) | Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker fedora fz ps](#x-docker-fedora-fz-ps) | Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect |


### x docker fedora fz img

Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover


- **Utilização**:

```sh
x docker fedora|fed fz img
```

### x docker fedora fz ps

Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect


- **Utilização**:

```sh
x docker fedora|fed fz ps
```

### x docker fedora snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente


- **Utilização**:

```sh
x docker fedora|fed snap <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
