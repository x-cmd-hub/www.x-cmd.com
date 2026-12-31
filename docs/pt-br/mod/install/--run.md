---
url: /pt-br/mod/install/--run.md
---
# x install --run

Executar o comando de instalação para instalar o software (seleção interativa por padrão)

## Exemplo

Selecionar interativamente e executar um comando de instalação do Git

```sh
x install git
```

Instalar o jq automaticamente com o brew

```sh
x install --auto brew/jq
```

Selecionar automaticamente o melhor método para instalar o bun

```sh
x install --auto best/bun
```

## Uso

```sh
x install --run [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do software ou formato com prefixo como brew/jq, sys/git, best/bun |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--auto` | Encaminhar automaticamente conforme o prefixo (brew/*, apt/*, npm/*, sys/*, best/*, etc.) |
