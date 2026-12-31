---
url: /pt-br/mod/repo.md
---
# x repo

Unificar caminhos de clonagem de repositórios de código para agentes de IA (padrão ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;, compartilhado entre agentes)


::: tip
A menos que o usuário especifique o contrário ou exista uma convenção em vigor, coloque os novos clones no layout padrão — o que permite o reuso entre agentes, a localização via `x repo` e a futura aceleração por sincronização ou cache compartilhado.
:::

::: tip
Sem a flag de formato, o terminal interativo abre o aplicativo csv; pipe ou redirecionamento gera TSV.
:::

::: tip
O bare guarda o estado remoto (refs/remotes/origin/*), os worktrees guardam o estado local (refs/heads/*); o update busca no primeiro, avança cada worktree e envia a branch de cada um ao remoto; um worktree com alterações locais dispara uma pergunta antes do envio (sem terminal, o envio é pulado e reportado).
:::

::: tip
Abrir no tmux: `x repo t <id>` ou `x tmux repo <id>`. A sessão é chamada `<provider>/<owner>/<name>` (github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb).
:::


## Exemplo

Padrão: resolver e então entrar no repositório local; clona se estiver ausente

```sh
x repo x-bash/repo
```

Exemplo: listar todos os repositórios clonados

```sh
x repo ls
```

Caminhos brutos: formato provider/org/repo, adequado para scripts

```sh
x repo ls --raw
```

Formato TSV: com cabeçalhos, adequado para pipes e awk

```sh
x repo ls --tsv
```

Formato CSV: adequado para planilhas e importação de banco de dados

```sh
x repo ls --csv
```

Resolver owner/name para o caminho local (owner contém sh, name contém re)

```sh
x repo which sh/re
```

which no modo difuso: uma / inicial passa pelo fuzzywhich

```sh
x repo which /sh/re
```

which no modo wt: @&lt;wtname&gt; é resolvido direto para o caminho do worktree (wtname pode ser branch / tag / SHA / nome do agente / id da issue)

```sh
x repo which x-bash/repo@feat~auth
```

cd explícito: equivale ao padrão x repo &lt;name&gt;

```sh
x repo cd x-bash/repo
```

atalho para fresh: resolver e então abrir no editor fresh

```sh
x repo fe x-bash/repo
```

atalho para code: resolver e então abrir no vscode; clona se estiver ausente

```sh
x repo c x-bash/repo
```

atalho para tmux: abrir (ou criar) a sessão :gh/x-bash/repo

```sh
x repo t x-bash/repo
```

Lote: resolver cada id e clonar ou atualizar cada um em sequência

```sh
x repo update x-bash/repo x-bash/brew
```

Preparação do espaço de trabalho multirrepositório: clonar ou atualizar cada id e imprimir os caminhos resolvidos para referências ../&lt;sibling&gt;

```sh
x repo prepare x-bash/repo x-bash/wsl
```

Placar do repositório: 1 GraphQL (com 16 contagens de busca aliaseadas) + 1 REST /stats/commit_activity, emite as seções about/timeline/popularity/language/recent, totalmente via API — não toca no clone local

```sh
x repo card x-cmd/install
```

Placar mais contagem de linhas: acrescenta a tabela CODE do loc depois do placar (clona ou atualiza o repositório)

```sh
x repo card --verbose jqlang/jq
```

Contagem de linhas: clonar ou atualizar e depois contar com tokei; lista código/comentários/brancos/arquivos por linguagem ordenados por código

```sh
x repo loc jqlang/jq
```

Forma padrão: criar ou anexar um worktree no branch feat/auth (novo branch a partir do HEAD se ausente; caso contrário, anexa)

```sh
x repo wt x-bash/repo feat/auth
```

Listar todos os worktrees do repositório (bare + wt padrão + extras)

```sh
x repo wt ls x-bash/repo
```

Remoção graciosa (git worktree remove; o registro worktrees/ do bare permanece sincronizado)

```sh
x repo wt rm x-bash/repo feat/auth
```

Reutilizar um caminho de wt: x repo which &lt;id&gt;@&lt;wtname&gt; é resolvido direto para o worktree

```sh
x repo which x-bash/repo@feat~auth
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x repo ls](/pt-br/mod/repo/ls.md) | Listar todos os repositórios de código clonados |
| [x repo which](/pt-br/mod/repo/which.md) | Resolver owner/name ou provider/owner/name para um caminho de clone local (um / inicial usa fuzzywhich para busca difusa) |
| [x repo cd](/pt-br/mod/repo/cd.md) | Resolver e então entrar no caminho do repositório local (clona se estiver ausente) |
| [x repo fresh](/pt-br/mod/repo/fresh.md) | Resolver e então abrir o repositório local no editor fresh |
| [x repo code](/pt-br/mod/repo/code.md) | Resolver e então abrir o repositório local no vscode (clona se estiver ausente) |
| [x repo tmux](/pt-br/mod/repo/tmux.md) | Resolver e então abrir uma sessão tmux (a nomenclatura segue x tmux repo; veja a dica) |
| [x repo update](/pt-br/mod/repo/update.md) | Resolver cada id; se já houver um clone local, atualizar todos os worktrees e enviar a branch de cada um ao remoto, caso contrário clonar; aceita vários id |
| [x repo prepare](/pt-br/mod/repo/prepare.md) | Preparar um espaço de trabalho local multirrepositório; clonar ou atualizar cada id e imprimir os caminhos resolvidos |
| [x repo card](/pt-br/mod/repo/card.md) | Emitir um placar do repositório: 1 GraphQL (com 24 contagens de busca aliaseadas e totais históricos) + 1 REST /stats/commit_activity, --auto por padrão (tabela em TTY / YAML no pipe), somente API, não toca no clone local |
| [x repo starhistory](/pt-br/mod/repo/starhistory.md) | Emite um TSV com o histórico de estrelas (date	count) no TTY e o acrescenta a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv |
| [x repo pulse](/pt-br/mod/repo/pulse.md) | Emite um TSV de instantâneo de métricas com 9 colunas (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) em 53 datas de agrupamento históricas (10 anuais + 12 mensais + 31 diárias) no TTY e o acrescenta a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv |
| [x repo init](/pt-br/mod/repo/init.md) | Move um bare de não inicializado para inicializado: cria o bare se ele não existir (clona o remoto quando acessível, senão cria um local), gera um README mínimo, faz commit, envia para main e então anexa o worktree padrão |
| [x repo rm](/pt-br/mod/repo/rm.md) | Remove um repositório: tira todos os worktrees com git worktree remove e depois o bare (perigoso — o bare guarda a única cópia dos commits) |
| [x repo loc](/pt-br/mod/repo/loc.md) | Contar as linhas de código no clone local (tokei) |
| [x repo wt](/pt-br/mod/repo/wt.md) | Gerenciar worktrees: criar ou anexar (padrão), criar explicitamente, listar (ls), remover (rm); um invólucro fino só de worktree, não faz fetch nem merge |
