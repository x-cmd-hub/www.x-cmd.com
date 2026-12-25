---
url: /pt-pt/mod/docker/debian.md
---
# x docker debian

Sandbox de aplicações baseada no Debian


::: tip
Esta funcionalidade está em fase de testes experimentais. Pode ser instável e sujeita a alterações significativas em versões futuras.
:::


## Exemplos

Executar o typeinc para testar a tua velocidade e precisão de digitação

```sh
xd deb typeinc
```

Usar a ferramenta oficial gemini-cli da Google para interagir com o modelo Gemini pela linha de comandos

```sh
xd deb --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e encaminhamento de bing.com

```sh
xd deb asn -n bing.com
```

Analisar o estado de registo e a disponibilidade de vários domínios

```sh
xd deb tldx x-cmd.com github.com xcmd-test.com
```

Executar o firework para apreciar bonitos fogos de artifício no terminal (usa cargo no contentor para obter e compilar a partir do projeto firework-rs)

```sh
xd deb cargo/firework-rs:firework
```

Canalizar as informações de caracteres ASCII no formato YAML para o yq processar

```sh
x ascii --yml | xd deb yq
```

## Utilização

```sh
x docker debian|deb [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker debian image](#x-docker-debian-image) | Gerir as imagens criadas por "x docker debian" (imagens com o prefixo xde-) |
| [x docker debian ps](#x-docker-debian-ps) | Ver os contentores criados por "x docker debian" (os com prefixo xde-) |
| [x docker debian fz](#x-docker-debian-fz) | Interface interativa de gestão do Docker baseada em fzf, que permite acesso rápido a contentores e imagens |
| [x docker debian snap](#x-docker-debian-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente |


### x docker debian image

Gerir as imagens criadas por "x docker debian" (imagens com o prefixo xde-)


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker debian image ls](#x-docker-debian-image-ls) | Listar imagens |
| [x docker debian image exist](#x-docker-debian-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker debian image id](#x-docker-debian-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker debian image lsid](#x-docker-debian-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker debian image ls

Listar imagens


- **Utilização**:

```sh
x docker debian|deb image|img ls
```

### x docker debian image exist

Verificar se uma imagem Docker específica existe


- **Exemplos**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Utilização**:

```sh
x docker debian|deb image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker debian image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplos**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Utilização**:

```sh
x docker debian|deb image|img id <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker debian image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Utilização**:

```sh
x docker debian|deb image|img lsid
```

### x docker debian ps

Ver os contentores criados por "x docker debian" (os com prefixo xde-)


- **Utilização**:

```sh
x docker debian|deb ps
```

### x docker debian fz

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
| [x docker debian fz img](#x-docker-debian-fz-img) | Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker debian fz ps](#x-docker-debian-fz-ps) | Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect |


### x docker debian fz img

Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover


- **Utilização**:

```sh
x docker debian|deb fz img
```

### x docker debian fz ps

Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect


- **Utilização**:

```sh
x docker debian|deb fz ps
```

### x docker debian snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente


- **Utilização**:

```sh
x docker debian|deb snap <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
