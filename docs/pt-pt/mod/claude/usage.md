---
url: /pt-pt/mod/claude/usage.md
---
# x claude usage

Analisa a utilização de tokens e os custos

## Exemplos

Mostra a utilização de tokens e os custos dos últimos 7 dias

```sh
x claude usage
```

Mostrar a utilização de tokens e os custos de 2025-12-25 até agora

```sh
x claude usage daily --start 2025-12-25
```

Mostrar a utilização de tokens e os custos agrupados por projeto

```sh
x claude usage projects
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | Utilização diária de tokens e custos |
| [x claude usage monthly](#x-claude-usage-monthly) | Utilização mensal de tokens e custos |
| [x claude usage projects](#x-claude-usage-projects) | Utilização de tokens e custos por projeto |


### x claude usage daily

Utilização diária de tokens e custos


- **Utilização**:

```sh
x claude usage daily [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--start` |  | Data de início |
| `--end` |  | Data de fim |


### x claude usage monthly

Utilização mensal de tokens e custos


- **Utilização**:

```sh
x claude usage monthly [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--start` |  | Mês de início |
| `--end` |  | Mês final |


### x claude usage projects

Utilização de tokens e custos por projeto


- **Utilização**:

```sh
x claude usage projects
```