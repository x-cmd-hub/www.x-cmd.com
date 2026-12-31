---
url: /pt-br/mod/install/--printinfo.md
---
# x install --printinfo

Imprimir informações detalhadas e todos os métodos de instalação de um software (sem executar)

## Exemplo

Imprimir informações detalhadas e todos os métodos de instalação do bun

```sh
x install --printinfo bun
```

Emitir as informações detalhadas do bun e todos os métodos no formato JSON

```sh
x install --printinfo --json bun
```

## Uso

```sh
x install --printinfo|--cat [FLAGS] <#1>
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
