---
url: /pt-pt/mod/wttr.md
---
# x wttr

wttr é um módulo de previsão do tempo que obtém, via wttr.in, informações meteorológicas em tempo real e previsões de 3 dias para qualquer local. Ele oferece suporte a cidades, aeroportos (códigos IATA), coordenadas GPS e códigos de área. Você também pode consultar as fases da lua e personalizar as unidades de temperatura e velocidade do vento.

## Exemplos

Exemplo: Mostrar o tempo no local atual

```sh
x wttr
```

Exemplo: Mostrar o tempo para a cidade de Zhongshan

```sh
x wttr zhongshan
```

Exemplo: Mostrar o tempo para Pequim

```sh
x wttr Beijing
```

Exemplo: Ver a fase atual da lua

```sh
x wttr moon
```

Exemplo: Ver a fase da lua em uma data específica

```sh
x wttr moon@2024-01-01
```

Exemplo: Ver o tempo no aplicativo interativo

```sh
x wttr --app
```

Exemplo: Mostrar o tempo de hoje (formato conciso)

```sh
x wttr --api "?1n"
```

Exemplo: Mostrar o tempo em unidades métricas

```sh
x wttr --unit m
```

Exemplo: Mostrar o tempo em unidades dos EUA

```sh
x wttr --unit u
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x wttr :help](/pt-pt/mod/wttr/:help.md) | Ver a documentação oficial de ajuda do wttr.in |
| [x wttr --app](/pt-pt/mod/wttr/--app.md) | Exibe a previsão do tempo para o local atual |
| [x wttr --api](/pt-pt/mod/wttr/--api.md) | Fornecer os parâmetros especificados |
| [x wttr --unit](/pt-pt/mod/wttr/--unit.md) | Definir globalmente a unidade de temperatura e velocidade do vento; por padrão é usado o parâmetro adapt(detecção automática) |
