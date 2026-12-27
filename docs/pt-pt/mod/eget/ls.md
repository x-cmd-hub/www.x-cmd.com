---
url: /pt-pt/mod/eget/ls.md
---
# x eget ls

Sem argumentos, lista todos os pacotes instaláveis com eget a partir do banco de dados do x install; com um repo, lista seus releases ou os artefatos de um release específico


::: tip Chamar `x eget ls` sem argumentos filtra o TSV do x install mantendo as linhas cuja coluna rule contenha `/eget`, e emite um TSV de 3 colunas: NAME / REPO / DESCRIPTION.
A lista é grande (~800 entradas) e própria para pipes: `x eget ls | grep ripgrep`, `x eget ls | head`, `x eget ls | fzf`.
:::


## Exemplos

Listar todos os pacotes instaláveis com eget (do x install)

```sh
x eget ls
```

Filtrar por palavra-chave

```sh
x eget ls | grep ripgrep
```

Listar todos os releases de um repo

```sh
x eget ls BurntSushi/ripgrep
```

Listar os artefatos de um release específico

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

Listar releases do GitLab

```sh
x eget ls gl:owner/repo
```

## Utilização

```sh
x eget ls [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Repositório (user/repo ou nome curto gh:/gl:/cb:) |
| `#2` | Tag do release (omita para listar todos os releases) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--forge` | Especificar forge |
| `--limit` | Máximo de releases a listar (padrão 20) |
| `--no-ccmd` | Ignorar o cache e forçar uma nova requisição à API |
