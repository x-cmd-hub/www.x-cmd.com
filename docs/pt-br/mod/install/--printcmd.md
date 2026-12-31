---
url: /pt-br/mod/install/--printcmd.md
---
# x install --printcmd

Imprimir apenas os comandos de instalação de um software (sem executar)

## Exemplo

Imprimir os comandos de instalação do bun

```sh
x install --printcmd bun
```

Emitir os comandos de instalação do bun no formato JSON

```sh
x install --printcmd --json bun
```

## Uso

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do software a consultar |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json` | Saída no formato JSON (para agentes de IA) |
| `--yml` | Saída no formato YAML |
