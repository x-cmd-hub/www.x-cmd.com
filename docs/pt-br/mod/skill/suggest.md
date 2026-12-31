---
url: /pt-br/mod/skill/suggest.md
---
# x skill suggest

Recomendar skills adequadas com base no contexto do projeto


::: tip Lê os arquivos de contexto do projeto → obtém a lista de skills habilitadas →
obtém a lista de todas as skills disponíveis → a IA recomenda as skills correspondentes.

Requer que o agente correspondente esteja instalado.
:::


## Uso

```sh
x skill suggest [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--agent` |  | Especificar o tipo de agente de IA |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--app` | Seleção e aplicação interativas |
| `--print` | Exibir apenas a lista de recomendações |
| `--auto` | Aplicar automaticamente todas as recomendações |
| `--fit` | Obter o caminho do arquivo de configuração do agente atual |
