---
url: /pt-pt/mod/skill/ls-remote.md
---
# x skill ls-remote

Listar todas as skills disponíveis do repositório remoto


::: tip Fontes de dados: módulos do x-cmd (x-mod/*), lista awesome de skills, repositórios do GitHub (--github).
Os dados são atualizados automaticamente a cada 7 dias. Usa 'x skill update' para forçar a atualização.
:::


## Exemplos

Exemplo: listar todas as skills em formato TSV

```sh
x skill lr --tsv
```

Exemplo: listar skills de um repositório do GitHub

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## Utilização

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--csv` | Saída em formato CSV |
| `--tsv` | Saída em formato TSV |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | Listar skills de um repositório do GitHub |


### x skill ls-remote --github

Listar skills de um repositório do GitHub


- **Utilização**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | URL do repositório do GitHub |
