---
url: /pt-pt/mod/wttr/--unit.md
---
# x wttr --unit

Definir globalmente a unidade de temperatura e velocidade do vento; por defeito é usado o parâmetro adapt(deteção automática)

## Exemplos

O servidor usa a unidade adequada com base no endereço do pedido

```sh
x wttr --unit adapt
```

A velocidade do vento é medida em quilómetros por hora e a temperatura em Celsius

```sh
x wttr --unit metric
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | O servidor usa a unidade adequada com base no endereço do pedido |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | A velocidade do vento é medida em milhas por hora e a temperatura em Fahrenheit |
| [x wttr --unit metric](#x-wttr-unit-metric) | A velocidade do vento é medida em quilómetros por hora e a temperatura em Celsius |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | A velocidade do vento é em metros por segundo e a temperatura em Celsius |


### x wttr --unit adapt

O servidor usa a unidade adequada com base no endereço do pedido


- **Utilização**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

A velocidade do vento é medida em milhas por hora e a temperatura em Fahrenheit


- **Utilização**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

A velocidade do vento é medida em quilómetros por hora e a temperatura em Celsius


- **Utilização**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

A velocidade do vento é em metros por segundo e a temperatura em Celsius


- **Utilização**:

```sh
x wttr --unit METRIC
```