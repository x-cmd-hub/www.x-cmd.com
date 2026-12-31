---
url: /pt-br/mod/install/--sys.md
---
# x install --sys

Instalar usando o gerenciador de pacotes do sistema (brew, apt, dnf, apk, etc.)

## Exemplo

Instalar o bun com o gerenciador de pacotes do sistema

```sh
x install --sys bun
```

Imprimir o comando de instalação do gerenciador de pacotes do sistema para o bun

```sh
x install --sys --printcmd bun
```

Instalar o bun diretamente com o gerenciador de pacotes do sistema (ignorar métodos registrados)

```sh
x install --sys --direct bun
```

## Uso

```sh
x install --sys [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do software a instalar |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--direct` | Ignorar os métodos registrados e usar diretamente o gerenciador de pacotes do sistema para instalar |
| `--printcmd`, `--dry-run` | Imprimir o comando de instalação do gerenciador de pacotes do sistema sem executá-lo |
