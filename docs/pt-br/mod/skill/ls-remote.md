---
url: /pt-br/mod/skill/ls-remote.md
---
# x skill ls-remote

Listar todas as skills disponíveis do repositório remoto


::: tip Fontes de dados: módulos do x-cmd (x-mod/*), lista awesome de skills, repositórios do GitHub (--github).
Os dados são atualizados automaticamente a cada 7 dias. Use 'x skill update' para forçar a atualização.
:::


## Exemplo

Exemplo: listar todas as skills em formato TSV

```sh
x skill lr --tsv
```

Exemplo: listar skills de um repositório do GitHub

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## Uso

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--csv` | Saída em formato CSV |
| `--tsv` | Saída em formato TSV |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | Listar skills de um repositório do GitHub |


### x skill ls-remote --github

Listar skills de um repositório do GitHub


- **Uso**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | URL do repositório do GitHub |
