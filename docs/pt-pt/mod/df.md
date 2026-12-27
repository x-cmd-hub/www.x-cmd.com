---
url: /pt-pt/mod/df.md
---
# x df

Versão aprimorada do comando `df` que combina a saída de `df` e `mount`.

Oferece vários formatos de saída: aplicativo TUI, CSV, TSV e bruto.



Colunas específicas da plataforma:
- Linux/Windows: Sistema de arquivos, Tipo, Tamanho, Usado, Disponível, Uso %, Mounted_path, Mounted_attr
- macOS: Sistema de arquivos, Tipo, Tamanho, Usado, Disponível, Capacidade, iused, ifree, %iused, Mounted_path, Mounted_attr


::: tip Comportamento padrão (--auto):
- TTY: TUI interativa
- Canalizado: formato TSV
:::


## Exemplos

Exibição interativa (TTY) ou saída TSV (canalizada)

```sh
x df
```

Exibir o uso do disco com o aplicativo TUI

```sh
x df --app
```

Exibir informações do disco em formato CSV

```sh
x df --csv
```

Exibir informações do disco em formato TSV

```sh
x df --tsv
```

Exibir tamanhos em forma numérica pura (sem conversão de unidades)

```sh
x df --numeric
```

## Utilização

```sh
x df
```