---
url: /pt-pt/mod/install/--sys.md
---
# x install --sys

Instalar usando o gestor de pacotes do sistema (brew, apt, dnf, apk, etc.)

## Exemplos

Instalar o bun com o gestor de pacotes do sistema

```sh
x install --sys bun
```

Imprimir o comando de instalação do gestor de pacotes do sistema para o bun

```sh
x install --sys --printcmd bun
```

Instalar o bun diretamente com o gestor de pacotes do sistema (ignorar métodos registados)

```sh
x install --sys --direct bun
```

## Utilização

```sh
x install --sys [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do software a instalar |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--direct` | Ignorar os métodos registados e usar diretamente o gestor de pacotes do sistema para instalar |
| `--printcmd`, `--dry-run` | Imprimir o comando de instalação do gestor de pacotes do sistema sem o executar |
