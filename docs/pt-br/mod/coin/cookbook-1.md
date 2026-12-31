---
url: /pt-br/mod/coin/cookbook-1.md
---

# x coin - Visualizador de informações da plataforma CoinCap

O módulo `x coin` é uma ferramenta de linha de comando poderosa para acessar e ver com facilidade as informações de criptomoedas da plataforma CoinCap. Sem as operações tediosas na web, você obtém os dados de que precisa com comandos simples.

::: tip
Por causa da indisponibilidade da Public API da qual o módulo depende, o módulo coin está indisponível no momento. Estamos buscando soluções alternativas, fique de olho
:::

## Início rápido

Depois de instalar o `x-cmd`, você pode usar direto o comando `x coin`. Este módulo oferece várias formas de ver as informações da plataforma CoinCap: aplicativo interativo, formato CSV e formato JSON.

### Aplicativo interativo (`--app`)

Quer ver os dados de forma mais intuitiva? Use o parâmetro `--app` para abrir o aplicativo interativo:

```bash
x coin --app
```

Esse aplicativo oferece uma interface amigável para navegar com facilidade pelas informações em tempo real de várias criptomoedas.


### Formato CSV (`--csv`)

Se precisar importar os dados para planilhas ou outras ferramentas de análise de dados, use o parâmetro `--csv` para exportar os dados em formato CSV:

```bash
x coin --csv > coin_data.csv
```

Isso salva as informações de criptomoedas da plataforma CoinCap no arquivo `coin_data.csv`.


### Formato JSON (`--json`)

Se preferir os dados em formato JSON, use o parâmetro `--json`:

```bash
x coin --json
```

Isso imprime as informações de criptomoedas da plataforma CoinCap em formato JSON, convenientemente para processamento programático.


## Uso avançado (pode ser suportado no futuro)

Versões futuras podem adicionar recursos mais avançados, como:

:::: ul
::: li **Filtragem e ordenação**
Restrinja ou ordene as linhas por métricas como capitalização de mercado ou preço.
:::
::: li **Campos personalizados**
Escolha quais colunas imprimir para a tabela continuar compacta.
:::
::: li **Frequência de atualização**
Deixe quem usa bastante ajustar de quanto em quanto tempo as cotações são atualizadas.
:::
::::

## Tratamento de erros e avisos

O módulo `x coin` se propõe a lidar com as mais variadas situações de erro e oferece mensagens de aviso amigáveis. Por exemplo, falhas de conexão de rede ou erros em requisições à API geram os avisos correspondentes.


## Mais informações

Visite nossa página inicial para mais informações: [https://x-cmd.com](https://x-cmd.com)


Espero que esta breve apresentação ajude você a começar rápido com o módulo `x coin`. Se tiver alguma dúvida ou sugestão, não hesite em entrar em contato.
