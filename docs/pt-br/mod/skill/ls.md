---
url: /pt-br/mod/skill/ls.md
---
# x skill ls

Listar as skills ativadas no projeto atual


::: tip Sem --skill-dir, são analisados os diretórios de projeto e globais de todos os agentes
(claude, codex, gemini e o genérico). Use --agent para limitar o escopo.
:::


## Uso

```sh
x skill ls [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--agent` |  | Especificar o tipo de agente de IA |
| `--skill-dir` |  | Especificar o diretório de skills |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--id` | Saída apenas os IDs das skills |
| `--fzapp` | Explorar e gerenciar interativamente com o FZF |
| `--preview` | Exibir em formato legível por humanos |
| `--tsv` | Saída em formato TSV |
| `--csv` | Saída em formato CSV |
