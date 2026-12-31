---
url: /pt-br/mod/hn.md
---
# x hn

Navegar no Hacker News na linha de comando, exibe por padrão as publicações principais. Você pode abrir links do HN e de artigos com o e u

## Exemplo

Exemplo: Ver as publicações principais do HN

```sh
x hn
```

Exemplo: Ver as publicações novas do HN

```sh
x hn new
```

Exemplo: Ver as melhores publicações do HN

```sh
x hn best
```

Exemplo: Ver as publicações de perguntas do HN

```sh
x hn ask
```

Exemplo: Ver as publicações show do HN

```sh
x hn show
```

Exemplo: Ver as publicações de emprego do HN

```sh
x hn job
```

Exemplo: Pesquisar nodejs no Hacker News

```sh
x hn : nodejs
```

Exemplo: Busca assistida por IA para llama3

```sh
x hn :: llama3
```

Exemplo: Ver a publicação com ID 12345

```sh
x hn item 12345
```

Exemplo: Ver o perfil do usuário dang

```sh
x hn user dang
```

Exemplo: Calcular o índice h do usuário dang

```sh
x hn hi dang
```

Exemplo: Ver as publicações principais 11-20 em formato JSON

```sh
x hn top --json 11,20
```

Exemplo: Ver as melhores publicações em modo de pré-visualização

```sh
x hn best --preview
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hn new](/pt-br/mod/hn/new.md) | Exibir as publicações novas do HN |
| [x hn top](/pt-br/mod/hn/top.md) | Exibir as publicações principais do HN |
| [x hn best](/pt-br/mod/hn/best.md) | Exibir as melhores publicações do HN |
| [x hn ask](/pt-br/mod/hn/ask.md) | Exibir as publicações de perguntas do HN |
| [x hn show](/pt-br/mod/hn/show.md) | Exibir as publicações show do HN |
| [x hn job](/pt-br/mod/hn/job.md) | Exibir as publicações de emprego do HN |
| [x hn item](/pt-br/mod/hn/item.md) | Ver o conteúdo da publicação especificada |
| [x hn user](/pt-br/mod/hn/user.md) | Exibir as informações de dados do usuário |
| [x hn hi](/pt-br/mod/hn/hi.md) | Calcular o índice h do usuário |
| [x hn init](/pt-br/mod/hn/init.md) | Inicializar a configuração no modo interativo |
| [x hn cfg](/pt-br/mod/hn/cfg.md) | Gerenciar itens de configuração como tempo de armazenamento de dados, localização dos dados e proxy, etc |
| [x hn cur](/pt-br/mod/hn/cur.md) | Gerenciamento de valores padrão da sessão atual |
| [x hn ddgo](/pt-br/mod/hn/ddgo.md) | Pesquisar informações no site do Hacker News usando DuckDuckGo |
| [x hn ddgoai](/pt-br/mod/hn/ddgoai.md) | Pesquisar informações no site do Hacker News usando DuckDuckGo e IA |
