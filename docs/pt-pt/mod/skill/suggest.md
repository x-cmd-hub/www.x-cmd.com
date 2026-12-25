---
url: /pt-pt/mod/skill/suggest.md
---
# x skill suggest

Recomendar skills adequadas com base no contexto do projeto


::: tip Lê os ficheiros de contexto do projeto → obtém a lista de skills ativadas →
obtém a lista de todas as skills disponíveis → a IA recomenda as skills correspondentes.

Requer que o agente correspondente esteja instalado.
:::


## Utilização

```sh
x skill suggest [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--agent` |  | Especificar o tipo de agente de IA |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--app` | Seleção e aplicação interativas |
| `--print` | Apresentar apenas a lista de recomendações |
| `--auto` | Aplicar automaticamente todas as recomendações |
| `--fit` | Obter o caminho do ficheiro de configuração do agente atual |
