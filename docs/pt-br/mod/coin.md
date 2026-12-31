---
url: /pt-br/mod/coin.md
---
# x coin

Veja as 100 criptomoedas com maior capitalização de mercado pela API pública do CoinPaprika


::: tip Os dados de mercado vêm da API pública do CoinPaprika (nenhuma chave de API necessária).
Os resultados são armazenados em cache por 60 s, permanecendo bem dentro do limite do nível gratuito.
:::


## Exemplo

Exemplo: ver as 100 criptomoedas com maior capitalização de mercado

```sh
x coin
```

Exemplo: ver os dados de mercado no aplicativo interativo

```sh
x coin --app
```

Exemplo: gerar os dados de mercado em formato CSV

```sh
x coin --csv
```

Exemplo: gerar os dados de mercado em formato JSON

```sh
x coin --json
```
## Introdução



O módulo coin é um módulo CoinCap CLI encapsulado com Shell e AWK, baseado na API do CoinCap, criado pela equipe do x-cmd. Ele tem como objetivo obter informações em tempo real da plataforma CoinCap de forma leve e eficiente.



## Principais recursos
- Como módulo do x-cmd, o módulo coin oferece funcionalidade completa e pronta para usar, além de uma completude de linha de comando amigável.
- O módulo coin segue a filosofia de design da CLI do x-cmd no desenho dos comandos, mantendo assim a consistência com as outras CLIs do x-cmd.
- Usa o sistema TUI do x-cmd para oferecer uma interface de linha de comando consistente e fácil de usar.
- Combinado com o módulo jo do x-cmd, as informações retornadas são filtradas e integradas, e depois convertidas em uma forma de apresentação mais legível para melhorar a experiência do usuário.

## Uso

```sh
x coin
```