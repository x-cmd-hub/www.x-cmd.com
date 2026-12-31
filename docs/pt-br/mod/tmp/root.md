---
url: /pt-br/mod/tmp/root.md
---
# x tmp root

Gerenciamento do diretório raiz temporário (padrão: get)

## Uso

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Subcomando (get, get_, set)<br>`get` &#124; `get_` &#124; `set` |
| `#2` | Caminho (necessário apenas para o subcomando set) |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | Obter o diretório raiz temporário atual |
| [x tmp root set](#x-tmp-root-set) | Definir o diretório raiz temporário |


### x tmp root get

Obter o diretório raiz temporário atual


- **Uso**:

```sh
x tmp root get
```

### x tmp root set

Definir o diretório raiz temporário


- **Uso**:

```sh
x tmp root set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do novo diretório raiz temporário |
