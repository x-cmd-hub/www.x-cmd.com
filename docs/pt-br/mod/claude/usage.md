---
url: /pt-br/mod/claude/usage.md
---
# x claude usage

Analise o uso de tokens e os custos

## Exemplo

Mostre o uso de tokens e os custos dos últimos 7 dias

```sh
x claude usage
```

Mostrar o uso de tokens e os custos de 2025-12-25 até agora

```sh
x claude usage daily --start 2025-12-25
```

Mostrar o uso de tokens e os custos agrupados por projeto

```sh
x claude usage projects
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | Uso diário de tokens e custos |
| [x claude usage monthly](#x-claude-usage-monthly) | Uso mensal de tokens e custos |
| [x claude usage projects](#x-claude-usage-projects) | Uso de tokens e custos por projeto |


### x claude usage daily

Uso diário de tokens e custos


- **Uso**:

```sh
x claude usage daily [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--start` |  | Data de início |
| `--end` |  | Data de término |


### x claude usage monthly

Uso mensal de tokens e custos


- **Uso**:

```sh
x claude usage monthly [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--start` |  | Mês de início |
| `--end` |  | Mês final |


### x claude usage projects

Uso de tokens e custos por projeto


- **Uso**:

```sh
x claude usage projects
```