---
url: /pt-pt/mod/eget/cache.md
---
# x eget cache

Gerenciamento unificado dos caches do eget (arquivos raw + binários snap extraídos)


::: tip O eget mantém dois caches:
- `cache/<owner>--<repo>/<version>/<asset>` — arquivo bruto baixado, verificado por SHA-256.
  - `snap/<owner>--<repo>/<version>/bin/<binary>` — binário extraído e pronto para executar.

`snap` / `use` / `upgrade` compartilham o cache snap; `download` usa por padrão o cache de arquivos.
:::

::: tip `clear` usa políticas diferentes: o arquivo mantém N versões por repositório (5 por padrão); snap mantém apenas `.default-version` (o binário ativo).
A versão padrão do snap é protegida por `clear` — para apagá-la, use `rm <owner/repo>` ou `purge`.
:::


## Exemplos

Listar todas as entradas do cache (colunas KIND / REPO / VERSION / BYTES)

```sh
x eget cache ls
```

Mostrar o caminho e o tamanho dos três caches (archive / snap / use list)

```sh
x eget cache info
```

Limpar: archive mantém 5 versões por repositório; snap mantém apenas .default-version

```sh
x eget cache clear 5
```

Remover o cache archive + snap de um repositório

```sh
x eget cache rm jqlang/jq
```

Remover por URL (equivalente a owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

Purgar tudo (irreversível)

```sh
x eget cache purge
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | Listar as entradas dos caches archive + snap (TSV: KIND / REPO / VERSION / BYTES / PATH) |
| [x eget cache info](#x-eget-cache-info) | Mostrar o caminho e o tamanho dos três caches |
| [x eget cache clear](#x-eget-cache-clear) | Podar versões antigas (archive mantém N por repositório, 5 por padrão; snap mantém .default-version) |
| [x eget cache purge](#x-eget-cache-purge) | Apagar os dois caches (irreversível) |
| [x eget cache rm](#x-eget-cache-rm) | Remover um único repositório de ambos os caches |


### x eget cache ls

Listar as entradas dos caches archive + snap (TSV: KIND / REPO / VERSION / BYTES / PATH)


- **Exemplos**:

Listar todas as entradas do cache

```sh
x eget cache ls
```

Mostrar as primeiras entradas

```sh
x eget cache ls | head
```

- **Utilização**:

```sh
x eget cache ls
```

### x eget cache info

Mostrar o caminho e o tamanho dos três caches


- **Exemplos**:

Mostrar o caminho e o tamanho de archive / snap / use list

```sh
x eget cache info
```

- **Utilização**:

```sh
x eget cache info
```

### x eget cache clear

Podar versões antigas (archive mantém N por repositório, 5 por padrão; snap mantém .default-version)


- **Exemplos**:

Limpar: archive mantém 5 versões por repositório; snap mantém apenas .default-version

```sh
x eget cache clear 5
```

Remover todos os arquivos, snap mantém apenas .default-version

```sh
x eget cache clear 0
```

- **Utilização**:

```sh
x eget cache clear
```

### x eget cache purge

Apagar os dois caches (irreversível)


- **Exemplos**:

Purgar tudo (irreversível; o próximo use/snap baixa novamente)

```sh
x eget cache purge
```

- **Utilização**:

```sh
x eget cache purge
```

### x eget cache rm

Remover um único repositório de ambos os caches


- **Exemplos**:

Remover por owner/repo

```sh
x eget cache rm jqlang/jq
```

Remover por URL (equivalente a owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **Utilização**:

```sh
x eget cache rm
```