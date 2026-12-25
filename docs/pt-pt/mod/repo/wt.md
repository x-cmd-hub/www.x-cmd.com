---
url: /pt-pt/mod/repo/wt.md
---
# x repo wt

Gerir worktrees: criar ou anexar (por defeito), criar explicitamente, listar (ls), remover (rm); um wrapper fino só de worktree, não faz fetch nem merge

## Exemplos

Por defeito: criar ou anexar em feat/auth (novo branch a partir do HEAD se não existir; caso contrário, anexa)

```sh
x repo wt x-bash/repo feat/auth
```

Listar worktrees: bare + wt predefinida + extras

```sh
x repo wt ls x-bash/repo
```

Remoção suave via git worktree remove; nunca uses rm -rf diretamente

```sh
x repo wt rm x-bash/repo feat/auth
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | Criar uma worktree para &lt;id&gt; no &lt;branch&gt; (forma explícita); equivale ao x repo wt &lt;id&gt; &lt;branch&gt; por defeito |
| [x repo wt ls](#x-repo-wt-ls) | Listar todas as worktrees de &lt;id&gt; (bare + wt predefinida + extras; o próprio bare não aparece no git worktree list) |
| [x repo wt rm](#x-repo-wt-rm) | Remoção suave da worktree de &lt;branch&gt; em &lt;id&gt;; usa git worktree remove e sincroniza o registo worktrees/ do bare; nunca uses rm -rf diretamente |


### x repo wt create

Criar uma worktree para &lt;id&gt; no &lt;branch&gt; (forma explícita); equivale ao x repo wt &lt;id&gt; &lt;branch&gt; por defeito


- **Utilização**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Id do repositório; aceita uma consulta difusa com / inicial |
| `#2` | Branch no qual criar ou anexar a worktree; criado a partir do HEAD se não existir, caso contrário anexado |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de create |


### x repo wt ls

Listar todas as worktrees de &lt;id&gt; (bare + wt predefinida + extras; o próprio bare não aparece no git worktree list)


- **Utilização**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Id do repositório; aceita uma consulta difusa com / inicial |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de ls |


### x repo wt rm

Remoção suave da worktree de &lt;branch&gt; em &lt;id&gt;; usa git worktree remove e sincroniza o registo worktrees/ do bare; nunca uses rm -rf diretamente


- **Utilização**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Id do repositório; aceita uma consulta difusa com / inicial |
| `#2` | Nome do branch da worktree a remover; tem de corresponder a uma worktree anexada, caso contrário o git dá erro |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de rm |
