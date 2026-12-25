---
url: /pt-pt/mod/coin/cookbook-1.md
---

# x coin - Visualizador de informações da plataforma CoinCap

O módulo `x coin` é uma ferramenta de linha de comandos poderosa para aceder e ver com facilidade as informações de criptomoedas da plataforma CoinCap. Sem as operações tediosas na web, tu obténs os dados de que precisas com comandos simples.

::: tip
Por causa da indisponibilidade da Public API da qual o módulo depende, o módulo coin está indisponível no momento. Estamos a procurar soluções alternativas, fica de olho
:::

## Início rápido

Depois de instalar o `x-cmd`, tu podes usar direto o comando `x coin`. Este módulo oferece várias formas de ver as informações da plataforma CoinCap: aplicação interativa, formato CSV e formato JSON.

### aplicação interativa (`--app`)

Queres ver os dados de forma mais intuitiva? Usa o parâmetro `--app` para abrir a aplicação interativa:

```bash
x coin --app
```

Essa aplicação oferece uma interface amigável para navegar com facilidade pelas informações em tempo real de várias criptomoedas.


### Formato CSV (`--csv`)

Se precisares importar os dados para folhas de cálculo ou outras ferramentas de análise de dados, usa o parâmetro `--csv` para exportar os dados em formato CSV:

```bash
x coin --csv > coin_data.csv
```

Isso guarda as informações de criptomoedas da plataforma CoinCap no ficheiro `coin_data.csv`.


### Formato JSON (`--json`)

Se preferires os dados em formato JSON, usa o parâmetro `--json`:

```bash
x coin --json
```

Isso imprime as informações de criptomoedas da plataforma CoinCap em formato JSON, convenientemente para processamento programático.


## Uso avançado (pode ser compatíveis no futuro)

Versões futuras podem adicionar recursos mais avançados, como:

:::: ul
::: li **Filtragem e ordenação**
Restrinja ou ordena as linhas por métricas como capitalização de mercado ou preço.
:::
::: li **Campos personalizados**
Escolhe quais colunas imprimir para a tabela continuar compacta.
:::
::: li **Frequência de atualização**
Deixa quem usa bastante ajustar de quanto em quanto tempo as cotações são atualizadas.
:::
::::

## Tratamento de erros e avisos

O módulo `x coin` propõe-se a lidar com as mais variadas situações de erro e oferece mensagens de aviso amigáveis. Por exemplo, falhas de ligação de rede ou erros em requisições à API geram os avisos correspondentes.


## Mais informações

Visita nossa página inicial para mais informações: [https://x-cmd.com](https://x-cmd.com)


Espero que esta breve apresentação te ajude a começar rápido com o módulo `x coin`. Se tiveres alguma dúvida ou sugestão, não hesite em entrar em contacto.
