---
url: /pt-pt/mod/tmp/root.md
---
# x tmp root

Gerenciamento do diretório raiz temporário (padrão: get)

## Utilização

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Subcomando (get, get_, set)<br>`get` &#124; `get_` &#124; `set` |
| `#2` | Caminho (necessário apenas para o subcomando set) |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | Obter o diretório raiz temporário atual |
| [x tmp root set](#x-tmp-root-set) | Definir o diretório raiz temporário |


### x tmp root get

Obter o diretório raiz temporário atual


- **Utilização**:

```sh
x tmp root get
```

### x tmp root set

Definir o diretório raiz temporário


- **Utilização**:

```sh
x tmp root set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do novo diretório raiz temporário |
