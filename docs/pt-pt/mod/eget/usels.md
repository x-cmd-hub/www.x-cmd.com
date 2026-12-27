---
url: /pt-pt/mod/eget/usels.md
---
# x eget usels

Listar todos os registros instalados com use (owner/repo e nome do binário), TSV com cabeçalho

## Exemplos

Listar todos os registros de instalação

```sh
x eget usels
```

Contar instalações (ignorar o cabeçalho)

```sh
x eget usels | tail -n +2 | wc -l
```

Filtrar por um repositório específico

```sh
x eget usels | grep ripgrep
```

## Utilização

```sh
x eget usels
```