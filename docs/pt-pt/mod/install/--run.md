---
url: /pt-pt/mod/install/--run.md
---
# x install --run

Executar o comando de instalação para instalar o software (seleção interativa por predefinição)

## Exemplos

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

## Utilização

```sh
x install --run [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do software ou formato com prefixo como brew/jq, sys/git, best/bun |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--auto` | Encaminhar automaticamente consoante o prefixo (brew/*, apt/*, npm/*, sys/*, best/*, etc.) |
