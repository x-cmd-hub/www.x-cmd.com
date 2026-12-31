---
url: /pt-br/mod/install/--best.md
---
# x install --best

Selecionar automaticamente o melhor método de instalação com base na prioridade

## Exemplo

Selecionar automaticamente o melhor método para instalar o bun

```sh
x install --best bun
```

Imprimir o melhor comando de instalação do bun sem executá-lo

```sh
x install --best --printcmd bun
```

Instalar o bun dando prioridade ao brew, com xpkg como alternativa

```sh
x install --best --priority brew,xpkg bun
```

Instalação em lote usando o melhor método

```sh
x install --best bun vim
```

## Uso

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome(s) do software a instalar |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | Lista de prioridade de ferramentas separada por vírgulas (ex.: brew,apt,uv) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--printcmd`, `--dry-run` | Imprimir o melhor comando de instalação sem executá-lo |
