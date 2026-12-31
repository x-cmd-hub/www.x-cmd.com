---
url: /pt-br/mod/repo/card.md
---
# x repo card

Emitir um placar do repositório: 1 GraphQL (com 24 contagens de busca aliaseadas e totais históricos) + 1 REST /stats/commit_activity, --auto por padrão (tabela em TTY / YAML no pipe), somente API, não toca no clone local


::: tip
`--verbose` delega para `x repo loc`: no TTY anexa a mesma tabela depois do placar e no YAML anexa `loc:` / `locTotal:` / `locPath:` (renomeados para não colidirem com o `total:` do próprio placar). Sem a flag, card continua sendo apenas API e nunca toca o disco.
:::

::: tip
Sem dependência de um clone local: head / lastCommit e a contagem de commits vêm todos da API do GitHub, então o placar funciona em repositórios ainda não clonados — não é preciso executar `x repo <id>` antes.
:::

::: tip
A saída por pipe ou redirecionamento é YAML bruto; o YAML 1.2 é um superconjunto de JSON para esses campos escalares, então a extração a jusante com `yq` funciona: por exemplo `x repo card x-cmd/install | yq '.popularity'`.
:::

::: tip
Seções YAML: `about:` (descrição / licença / página inicial / head / versão mais recente / momento da coleta), `timeline:` (criação / último commit / data da última release), `popularity:` (star / watcher / fork / release / contributor / pullRequest / issue), `language:` + `totalLine` (bytes do linguist), `recent:` (contagens de release / PRs mesclados / PRs abertos / issues fechadas / issues abertas / commits nas janelas de 30d / 60d / 90d / 180d / 360d / 720d), `total:` (as mesmas seis métricas em todo o histórico do repositório).
:::

::: tip
**Como ler as métricas por janela**: `mergedPR` / `openPR` / `closedIssue` / `openIssue` filtram todas pelo **momento de criação** (`created:>since`), enquanto aberto / mesclado / fechado é o estado **no momento da consulta**, não uma foto no fim da janela. Assim, `last180d openPR: 47` significa «47 dos PRs abertos nos últimos 180 dias continuam abertos agora», e não «havia 47 PRs abertos há 180 dias». Consequências: `openPR` / `openIssue` medem a fila de espera, não o fluxo — crescem de forma monótona com o tamanho da janela e convergem para o total atual de itens abertos (a linha `total:`); e `mergedPR + openPR + fechados sem merge = PRs criados nessa janela`, os três sendo mutuamente exclusivos, mas não exaustivos entre si.
:::

::: tip
**Autenticação do GitHub**: o placar precisa de um token para ser confiável (GraphQL anônimo é limitado a 60 requisições/hora). Ordem de resolução do token: `gh auth token`, depois `$GH_TOKEN`, depois `$GITHUB_TOKEN`.
:::


## Exemplo

Básico: o --auto padrão exibe uma tabela colorida em TTY e YAML em pipe/redirecionamento (6 janelas fixas mais uma linha de total)

```sh
x repo card jqlang/jq
```

Com contagem de linhas: acrescenta o resultado do x repo loc (o único caminho que toca o disco)

```sh
x repo card --verbose jqlang/jq
```

Extraia a seção popularity via yq

```sh
x repo card x-cmd/install | yq '.popularity'
```

Persistir como YAML: --yml fixa a saída bruta, redirecionando para um arquivo para ferramentas posteriores

```sh
x repo card --yml x-cmd/install > card.yml
```

## Uso

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--days` |  | Adicionar uma janela de estatísticas de N dias (90 por padrão; as janelas 30/60/180/360/720 estão sempre presentes e valores duplicados são unificados) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--tty` | Forçar saída em tabela colorida |
| `--yml` | Forçar saída YAML bruta |
| `--auto` | Selecionar automaticamente o formato de saída (padrão; TTY -&gt; --tty, pipe/redirecionamento -&gt; --yml) |
| `--verbose`, `-v` | Acrescenta a contagem de linhas do x repo loc (clona ou atualiza o repositório — o único caminho de card que toca o disco) |
| `-h` | Mostrar a ajuda de card |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido |


### x repo card id

Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido


- **Uso**:

```sh
x repo card id
```