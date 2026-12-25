---
url: /pt-pt/mod/repo/card.md
---
# x repo card

Emitir um placar do repositório: 1 GraphQL (com 24 contagens de pesquisa com alias e totais históricos) + 1 REST /stats/commit_activity, --auto por defeito (tabela em TTY / YAML no pipe), apenas API, não toca no clone local


::: tip
`--verbose` delega em `x repo loc`: no TTY anexa a mesma tabela depois do placar e no YAML anexa `loc:` / `locTotal:` / `locPath:` (com o nome alterado para não colidirem com o `total:` do próprio placar). Sem a flag, card continua a usar apenas a API e nunca toca no disco.
:::

::: tip
Sem depender de um clone local: head / lastCommit e a contagem de commits vêm todos da API do GitHub, pelo que o placar funciona em repositórios ainda não clonados — não é preciso executar primeiro `x repo <id>`.
:::

::: tip
A saída por pipe ou redirecionamento é YAML bruto; o YAML 1.2 é um superconjunto de JSON para esses campos escalares, pelo que a extração a jusante com `yq` funciona: por exemplo `x repo card x-cmd/install | yq '.popularity'`.
:::

::: tip
Secções YAML: `about:` (descrição / licença / página inicial / head / versão mais recente / momento da recolha), `timeline:` (criação / último commit / data da última release), `popularity:` (star / watcher / fork / release / contributor / pullRequest / issue), `language:` + `totalLine` (bytes do linguist), `recent:` (contagens de release / PRs integrados / PRs abertos / issues fechadas / issues abertas / commits nas janelas de 30d / 60d / 90d / 180d / 360d / 720d), `total:` (as mesmas seis métricas em todo o histórico do repositório).
:::

::: tip
**Como ler as métricas por janela**: `mergedPR` / `openPR` / `closedIssue` / `openIssue` filtram todas pelo **momento de criação** (`created:>since`), enquanto aberto / integrado / fechado é o estado **no momento da consulta**, não um instantâneo no fim da janela. Assim, `last180d openPR: 47` significa «47 dos PRs abertos nos últimos 180 dias continuam abertos agora», e não «havia 47 PRs abertos há 180 dias». Consequências: `openPR` / `openIssue` medem a fila de espera, não o fluxo — crescem de forma monótona com o tamanho da janela e convergem para o total atual de itens abertos (a linha `total:`); e `mergedPR + openPR + fechados sem merge = PRs criados nessa janela`, sendo os três mutuamente exclusivos, mas não exaustivos entre si.
:::

::: tip
**Autenticação do GitHub**: o placar precisa de um token para ser fiável (o GraphQL anónimo está limitado a 60 pedidos/hora). Ordem de resolução do token: `gh auth token`, depois `$GH_TOKEN`, depois `$GITHUB_TOKEN`.
:::


## Exemplos

Básico: o --auto predefinido apresenta uma tabela colorida em TTY e YAML em pipe/redirecionamento (6 janelas fixas mais uma linha de total)

```sh
x repo card jqlang/jq
```

Com contagem de linhas: acrescenta o resultado do x repo loc (o único caminho que toca no disco)

```sh
x repo card --verbose jqlang/jq
```

Extrai a secção popularity via yq

```sh
x repo card x-cmd/install | yq '.popularity'
```

Persistir como YAML: --yml fixa a saída bruta, redirecionando para um ficheiro para ferramentas posteriores

```sh
x repo card --yml x-cmd/install > card.yml
```

## Utilização

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--days` |  | Adicionar uma janela de estatísticas de N dias (90 por defeito; as janelas 30/60/180/360/720 estão sempre presentes e os valores duplicados são unificados) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tty` | Forçar a saída em tabela colorida |
| `--yml` | Forçar a saída YAML bruta |
| `--auto` | Selecionar automaticamente o formato de saída (predefinição; TTY -&gt; --tty, pipe/redirecionamento -&gt; --yml) |
| `--verbose`, `-v` | Acrescenta a contagem de linhas do x repo loc (clona ou atualiza o repositório — o único caminho de card que toca no disco) |
| `-h` | Mostrar a ajuda de card |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido |


### x repo card id

Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido


- **Utilização**:

```sh
x repo card id
```