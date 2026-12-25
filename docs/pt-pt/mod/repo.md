---
url: /pt-pt/mod/repo.md
---
# x repo

Unificar os caminhos de clonagem de repositórios de código para agentes de IA (por defeito ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;, partilhado entre agentes)


::: tip
A menos que o utilizador especifique o contrário ou exista uma convenção em vigor, coloca os novos clones no layout predefinido — o que permite a reutilização entre agentes, a localização via `x repo` e a futura aceleração por sincronização ou cache partilhada.
:::

::: tip
Sem a flag de formato, o terminal interativo abre a aplicação csv; um pipe ou redirecionamento gera TSV.
:::

::: tip
O bare guarda o estado remoto (refs/remotes/origin/*), as worktrees guardam o estado local (refs/heads/*); o update faz fetch no primeiro, avança cada worktree e envia o branch de cada uma para o remoto; uma worktree com alterações locais faz surgir uma pergunta antes do envio (sem terminal, o envio é saltado e reportado).
:::

::: tip
Abrir no tmux: `x repo t <id>` ou `x tmux repo <id>`. A sessão chama-se `<provider>/<owner>/<name>` (github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb).
:::


## Exemplos

Por defeito: resolver e depois entrar no repositório local; clona se não existir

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

Formato CSV: adequado para folhas de cálculo e importação em bases de dados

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

which no modo wt: @&lt;wtname&gt; é resolvido diretamente para o caminho da worktree (wtname pode ser branch / tag / SHA / nome do agente / id da issue)

```sh
x repo which x-bash/repo@feat~auth
```

cd explícito: equivale ao x repo &lt;name&gt; por defeito

```sh
x repo cd x-bash/repo
```

atalho para fresh: resolver e depois abrir no editor fresh

```sh
x repo fe x-bash/repo
```

atalho para code: resolver e depois abrir no vscode; clona se não existir

```sh
x repo c x-bash/repo
```

atalho para tmux: abrir (ou criar) a sessão :gh/x-bash/repo

```sh
x repo t x-bash/repo
```

Em lote: resolver cada id e clonar ou atualizar cada um em sequência

```sh
x repo update x-bash/repo x-bash/brew
```

Preparação do workspace multirrepositório: clonar ou atualizar cada id e imprimir os caminhos resolvidos para referências ../&lt;sibling&gt;

```sh
x repo prepare x-bash/repo x-bash/wsl
```

Placar do repositório: 1 GraphQL (com 16 contagens de pesquisa com alias) + 1 REST /stats/commit_activity, emite as secções about/timeline/popularity/language/recent, totalmente via API — não toca no clone local

```sh
x repo card x-cmd/install
```

Placar mais contagem de linhas: acrescenta a tabela CODE do loc depois do placar (clona ou atualiza o repositório)

```sh
x repo card --verbose jqlang/jq
```

Contagem de linhas: clonar ou atualizar e depois contar com tokei; lista código/comentários/linhas em branco/ficheiros por linguagem, ordenados por código

```sh
x repo loc jqlang/jq
```

Forma predefinida: criar ou anexar uma worktree no branch feat/auth (novo branch a partir do HEAD se não existir; caso contrário, anexa)

```sh
x repo wt x-bash/repo feat/auth
```

Listar todas as worktrees do repositório (bare + wt predefinida + extras)

```sh
x repo wt ls x-bash/repo
```

Remoção suave (git worktree remove; o registo worktrees/ do bare permanece sincronizado)

```sh
x repo wt rm x-bash/repo feat/auth
```

Reutilizar um caminho de wt: x repo which &lt;id&gt;@&lt;wtname&gt; é resolvido diretamente para a worktree

```sh
x repo which x-bash/repo@feat~auth
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x repo ls](/pt-pt/mod/repo/ls.md) | Listar todos os repositórios de código clonados |
| [x repo which](/pt-pt/mod/repo/which.md) | Resolver owner/name ou provider/owner/name para um caminho de clone local (uma / inicial usa fuzzywhich para pesquisa difusa) |
| [x repo cd](/pt-pt/mod/repo/cd.md) | Resolver e depois entrar no caminho do repositório local (clona se não existir) |
| [x repo fresh](/pt-pt/mod/repo/fresh.md) | Resolver e depois abrir o repositório local no editor fresh |
| [x repo code](/pt-pt/mod/repo/code.md) | Resolver e depois abrir o repositório local no vscode (clona se não existir) |
| [x repo tmux](/pt-pt/mod/repo/tmux.md) | Resolver e depois abrir uma sessão tmux (a nomenclatura segue x tmux repo; vê a dica) |
| [x repo update](/pt-pt/mod/repo/update.md) | Resolver cada id; se já existir um clone local, atualizar todas as worktrees e enviar o branch de cada uma para o remoto, caso contrário clonar; aceita vários id |
| [x repo prepare](/pt-pt/mod/repo/prepare.md) | Preparar um workspace local multirrepositório; clonar ou atualizar cada id e imprimir os caminhos resolvidos |
| [x repo card](/pt-pt/mod/repo/card.md) | Emitir um placar do repositório: 1 GraphQL (com 24 contagens de pesquisa com alias e totais históricos) + 1 REST /stats/commit_activity, --auto por defeito (tabela em TTY / YAML no pipe), apenas API, não toca no clone local |
| [x repo starhistory](/pt-pt/mod/repo/starhistory.md) | Emite um TSV com o histórico de estrelas (date	count) no TTY e acrescenta-o a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv |
| [x repo pulse](/pt-pt/mod/repo/pulse.md) | Emite um TSV de instantâneo de métricas com 9 colunas (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) em 53 datas de agrupamento históricas (10 anuais + 12 mensais + 31 diárias) no TTY e acrescenta-o a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv |
| [x repo init](/pt-pt/mod/repo/init.md) | Passa um bare de não inicializado para inicializado: cria o bare se não existir (clona o remoto quando acessível, senão cria um local), gera um README mínimo, faz commit, envia para main e depois anexa a worktree predefinida |
| [x repo rm](/pt-pt/mod/repo/rm.md) | Remove um repositório: retira todas as worktrees com git worktree remove e depois o bare (perigoso — o bare guarda a única cópia dos commits) |
| [x repo loc](/pt-pt/mod/repo/loc.md) | Contar as linhas de código no clone local (tokei) |
| [x repo wt](/pt-pt/mod/repo/wt.md) | Gerir worktrees: criar ou anexar (por defeito), criar explicitamente, listar (ls), remover (rm); um wrapper fino só de worktree, não faz fetch nem merge |
