---
url: /pt-pt/mod/coin.md
---
# x coin

Vê as 100 criptomoedas com maior capitalização de mercado através da API pública do CoinPaprika


::: tip Os dados de mercado vêm da API pública do CoinPaprika (não é necessária chave de API).
Os resultados são guardados em cache durante 60 s, ficando bem dentro do limite do nível gratuito.
:::


## Exemplos

Exemplo: ver as 100 criptomoedas com maior capitalização de mercado

```sh
x coin
```

Exemplo: ver os dados de mercado na aplicação interativa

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



O módulo coin é um módulo CoinCap CLI encapsulado com Shell e AWK, baseado na API do CoinCap, criado pela equipa do x-cmd. Ele tem como objetivo obter informações em tempo real da plataforma CoinCap de forma leve e eficiente.



## Principais recursos
- Como módulo do x-cmd, o módulo coin oferece funcionalidade completa e pronta para usar, além de uma completude de linha de comandos amigável.
- O módulo coin segue a filosofia de design da CLI do x-cmd no desenho dos comandos, mantendo assim a consistência com as outras CLIs do x-cmd.
- Usa o sistema TUI do x-cmd para oferecer uma interface de linha de comandos consistente e fácil de usar.
- Combinado com o módulo jo do x-cmd, as informações retornadas são filtradas e integradas, e depois convertidas numa forma de apresentação mais legível para melhorar a experiência do utilizador.

## Utilização

```sh
x coin
```