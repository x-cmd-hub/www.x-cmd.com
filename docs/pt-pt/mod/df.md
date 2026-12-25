---
url: /pt-pt/mod/df.md
---
# x df

Versão melhorada do comando `df` que combina a saída de `df` e `mount`.

Oferece vários formatos de saída: aplicação TUI, CSV, TSV e em bruto.



Colunas específicas da plataforma:
- Linux/Windows: Sistema de ficheiros, Tipo, Tamanho, Usado, Disponível, Uso %, Mounted_path, Mounted_attr
- macOS: Sistema de ficheiros, Tipo, Tamanho, Usado, Disponível, Capacidade, iused, ifree, %iused, Mounted_path, Mounted_attr


::: tip Comportamento predefinido (--auto):
- TTY: TUI interativa
- Canalizado: formato TSV
:::


## Exemplos

Apresentação interativa (TTY) ou saída TSV (canalizada)

```sh
x df
```

Apresentar a utilização do disco com a aplicação TUI

```sh
x df --app
```

Apresentar informações do disco em formato CSV

```sh
x df --csv
```

Apresentar informações do disco em formato TSV

```sh
x df --tsv
```

Apresentar tamanhos em forma numérica pura (sem conversão de unidades)

```sh
x df --numeric
```

## Utilização

```sh
x df
```