---
url: /pt-pt/mod/eget/cache.md
---
# x eget cache

Gestão unificada das caches do eget (arquivos raw + binários snap extraídos)


::: tip O eget mantém duas caches:
- `cache/<owner>--<repo>/<version>/<asset>` — ficheiro em bruto descarregado, verificado por SHA-256.
  - `snap/<owner>--<repo>/<version>/bin/<binary>` — binário extraído e pronto a executar.

`snap` / `use` / `upgrade` partilham a cache snap; `download` usa por defeito a cache de arquivos.
:::

::: tip `clear` usa políticas diferentes: a cache de arquivos mantém N versões por repositório (5 por defeito); snap mantém apenas `.default-version` (o binário ativo).
A versão predefinida do snap é protegida por `clear` — para a apagar, usa `rm <owner/repo>` ou `purge`.
:::


## Exemplos

Listar todas as entradas da cache (colunas KIND / REPO / VERSION / BYTES)

```sh
x eget cache ls
```

Mostrar o caminho e o tamanho das três caches (archive / snap / use list)

```sh
x eget cache info
```

Limpar: archive mantém 5 versões por repositório; snap mantém apenas .default-version

```sh
x eget cache clear 5
```

Remover a cache archive + snap de um repositório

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
| [x eget cache ls](#x-eget-cache-ls) | Listar as entradas das caches archive + snap (TSV: KIND / REPO / VERSION / BYTES / PATH) |
| [x eget cache info](#x-eget-cache-info) | Mostrar o caminho e o tamanho das três caches |
| [x eget cache clear](#x-eget-cache-clear) | Eliminar versões antigas (archive mantém N por repositório, 5 por defeito; snap mantém .default-version) |
| [x eget cache purge](#x-eget-cache-purge) | Apagar as duas caches (irreversível) |
| [x eget cache rm](#x-eget-cache-rm) | Remover um único repositório de ambas as caches |


### x eget cache ls

Listar as entradas das caches archive + snap (TSV: KIND / REPO / VERSION / BYTES / PATH)


- **Exemplos**:

Listar todas as entradas da cache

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

Mostrar o caminho e o tamanho das três caches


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

Eliminar versões antigas (archive mantém N por repositório, 5 por defeito; snap mantém .default-version)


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

Apagar as duas caches (irreversível)


- **Exemplos**:

Purgar tudo (irreversível; o próximo use/snap descarrega novamente)

```sh
x eget cache purge
```

- **Utilização**:

```sh
x eget cache purge
```

### x eget cache rm

Remover um único repositório de ambas as caches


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