---
url: /pt-pt/mod/docker/kali.md
---
# x docker kali

Sandbox de aplicações baseada no Kali


::: tip
Esta funcionalidade está em fase de testes experimentais. Pode ser instável e sujeita a alterações significativas em versões futuras.
:::


## Exemplos

Executar o typeinc para testar a tua velocidade e precisão de digitação

```sh
xd kal typeinc
```

Usar a ferramenta oficial gemini-cli da Google para interagir com o modelo Gemini pela linha de comandos

```sh
xd kal --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar as informações de ASN e encaminhamento de bing.com

```sh
xd kal asn -n bing.com
```

Analisar o estado de registo e a disponibilidade de vários domínios

```sh
xd kal tldx x-cmd.com github.com xcmd-test.com
```

Executar o firework para apreciar bonitos fogos de artifício no terminal (usa cargo no contentor para obter e compilar a partir do projeto firework-rs)

```sh
xd kal cargo/firework-rs:firework
```

Canalizar as informações de caracteres ASCII no formato YAML para o yq processar

```sh
x ascii --yml | xd kal yq
```

## Utilização

```sh
x docker kali|kal [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker kali image](#x-docker-kali-image) | Gerir as imagens criadas por "x docker kali" (imagens com o prefixo xka-) |
| [x docker kali ps](#x-docker-kali-ps) | Ver os contentores criados por "x docker kali" (os com prefixo xka-) |
| [x docker kali fz](#x-docker-kali-fz) | Interface interativa de gestão do Docker baseada em fzf, que permite acesso rápido a contentores e imagens |
| [x docker kali snap](#x-docker-kali-snap) | Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente |


### x docker kali image

Gerir as imagens criadas por "x docker kali" (imagens com o prefixo xka-)


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker kali image ls](#x-docker-kali-image-ls) | Listar imagens |
| [x docker kali image exist](#x-docker-kali-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker kali image id](#x-docker-kali-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker kali image lsid](#x-docker-kali-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker kali image ls

Listar imagens


- **Utilização**:

```sh
x docker kali|kal image|img ls
```

### x docker kali image exist

Verificar se uma imagem Docker específica existe


- **Exemplos**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Utilização**:

```sh
x docker kali|kal image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker kali image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplos**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Utilização**:

```sh
x docker kali|kal image|img id <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker kali image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Utilização**:

```sh
x docker kali|kal image|img lsid
```

### x docker kali ps

Ver os contentores criados por "x docker kali" (os com prefixo xka-)


- **Utilização**:

```sh
x docker kali|kal ps
```

### x docker kali fz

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
| [x docker kali fz img](#x-docker-kali-fz-img) | Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker kali fz ps](#x-docker-kali-fz-ps) | Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect |


### x docker kali fz img

Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover


- **Utilização**:

```sh
x docker kali|kal fz img
```

### x docker kali fz ps

Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect


- **Utilização**:

```sh
x docker kali|kal fz ps
```

### x docker kali snap

Executar o pacote especificado. Se a imagem não estiver disponível localmente, será construída automaticamente


- **Utilização**:

```sh
x docker kali|kal snap <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comandos disponíveis do software |
