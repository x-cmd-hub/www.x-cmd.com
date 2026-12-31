---
url: /pt-br/mod/repo/wt.md
---
# x repo wt

Gerenciar worktrees: criar ou anexar (padrão), criar explicitamente, listar (ls), remover (rm); um invólucro fino só de worktree, não faz fetch nem merge

## Exemplo

Padrão: criar ou anexar em feat/auth (novo branch a partir do HEAD se ausente; caso contrário, anexa)

```sh
x repo wt x-bash/repo feat/auth
```

Listar worktrees: bare + wt padrão + extras

```sh
x repo wt ls x-bash/repo
```

Remoção graciosa via git worktree remove; nunca use rm -rf diretamente

```sh
x repo wt rm x-bash/repo feat/auth
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | Criar um worktree para &lt;id&gt; no &lt;branch&gt; (forma explícita); equivale ao padrão x repo wt &lt;id&gt; &lt;branch&gt; |
| [x repo wt ls](#x-repo-wt-ls) | Listar todos os worktrees de &lt;id&gt; (bare + wt padrão + extras; o próprio bare não aparece no git worktree list) |
| [x repo wt rm](#x-repo-wt-rm) | Remoção graciosa do worktree de &lt;branch&gt; em &lt;id&gt;; usa git worktree remove e sincroniza o registro worktrees/ do bare; nunca use rm -rf diretamente |


### x repo wt create

Criar um worktree para &lt;id&gt; no &lt;branch&gt; (forma explícita); equivale ao padrão x repo wt &lt;id&gt; &lt;branch&gt;


- **Uso**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Id do repositório; aceita uma consulta difusa com / inicial |
| `#2` | Branch em que criar ou anexar o worktree; criado a partir do HEAD se ausente, caso contrário anexado |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de create |


### x repo wt ls

Listar todos os worktrees de &lt;id&gt; (bare + wt padrão + extras; o próprio bare não aparece no git worktree list)


- **Uso**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Id do repositório; aceita uma consulta difusa com / inicial |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de ls |


### x repo wt rm

Remoção graciosa do worktree de &lt;branch&gt; em &lt;id&gt;; usa git worktree remove e sincroniza o registro worktrees/ do bare; nunca use rm -rf diretamente


- **Uso**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Id do repositório; aceita uma consulta difusa com / inicial |
| `#2` | Nome do branch do worktree a remover; deve corresponder a um worktree anexado, caso contrário o git acusa erro |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de rm |
