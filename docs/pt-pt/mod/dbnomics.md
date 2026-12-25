---
url: /pt-pt/mod/dbnomics.md
---
# x dbnomics

O DBnomics é um dos maiores agregadores de dados económicos do mundo, abrangendo dados gratuitos do FMI, Banco Mundial, BCE e mais.

Este módulo é um wrapper CLI leve do x-cmd para a DBnomics Web API (v22).


::: tip Não é necessária autenticação. Todos os pedidos da API são armazenados em cache durante 1 hora via x ccmd.
Documentação: https://api.db.nomics.world/v22
:::

::: tip Percurso de exploração recomendado:
1. x dbnomics alias — ver os aliases predefinidos (us.cpi, bis.eur etc.)
2. x dbnomics search &lt;keyword&gt; — pesquisa de texto integral em conjuntos de dados
3. x dbnomics provider — navegar pelos providers de dados
4. x dbnomics dataset &lt;provider&gt; — navegar por conjuntos de dados específicos
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — listar séries
:::

::: tip Como encontrar um ID de série completo:
1. x dbnomics provider — encontrar provider_code (ex.: FMI, BIS)
2. x dbnomics dataset &lt;provider&gt; — encontrar dataset_code (ex.: WEO:2024-10)
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — encontrar series_code

Formato do ID completo: provider_code/dataset_code/series_code
:::

::: tip
O subcomando data tem suporte apenas a uma única série. Usa align para a saída alinhada de várias séries.
:::

::: tip Notas sobre unidades do WEO do FMI: persons = milhões, us_dollars = milhares de milhões, pcent_change = variação percentual.
A API do DBnomics não fornece informação de magnitude; consulta a documentação oficial de cada fonte de dados.
:::

::: tip Alias dinâmico do WEO do FMI — imf.&lt;cc&gt;.&lt;suffix&gt;
Exemplos: imf.th.gdp (PIB da Tailândia), imf.kr.cpi (IPC da Coreia), imf.cn.gdp.growth (crescimento do PIB da China)

Códigos de país: x dbnomics code region2

Sufixos de indicador: x dbnomics code weoseries
:::

::: tip Alias dinâmico de grupos económicos do WEO do FMI — imf.&lt;group&gt;.&lt;suffix&gt;
Exemplos: imf.eu.gdp (PIB da UE), imf.g7.gdp.growth (crescimento do G7), imf.asean.ppp (PPC da ASEAN)

Grupos: eu (UE), euro (zona euro), g7, asean, world, advanced, emerging, latam, mideast, devasia, africa, deveur

Lista completa: x dbnomics code weoagg
:::

::: tip Alias dinâmico de taxas de câmbio do BIS — bis.&lt;currency&gt; (mensal em relação ao USD)
Exemplos: bis.eur (euro), bis.cny (CNY), bis.jpy (JPY)

Códigos de moeda: x dbnomics code currency
:::

::: tip Alias dinâmico de taxas de juro de bancos centrais do BIS — bis.rate.&lt;cc&gt; (taxa diretora mensal)
Exemplos: bis.rate.us (Fed), bis.rate.eu (BCE), bis.rate.jp (BOJ)

Códigos de país: x dbnomics code cbpol
:::

::: tip Os aliases predefinidos (bls.cpi, fed.10y, wb.gold etc.) são geridos por x dbnomics alias.
IDs sem / são comparados primeiro com os padrões dinâmicos e depois com a tabela de aliases predefinidos.
:::

::: tip Os indicadores gov.* distinguem valores absolutos de razões: gov.revenue é em moeda nacional, gov.revenue.gdp é % do PIB.
ppp.share é a participação do país no PIB mundial (base PPP).
:::


## Exemplos

Obter a taxa de crescimento do PIB da China (WEO do FMI anual)

```sh
x dbnomics data imf.cn.gdp.growth
```

Obter o PIB PPP dos EUA (paridade do poder de compra)

```sh
x dbnomics data imf.us.ppp
```

Obter a dívida pública dos EUA (% do PIB)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

Obter a receita pública dos EUA (% do PIB)

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

Obter a inflação subjacente dos EUA (excluindo alimentos e energia)

```sh
x dbnomics data imf.us.core.inflation
```

Obter o hiato do produto dos EUA (% do PIB potencial)

```sh
x dbnomics data imf.us.output.gap
```

Obter o emprego no Japão (milhões)

```sh
x dbnomics data imf.jp.employment
```

Obter a poupança nacional da Coreia do Sul (% do PIB)

```sh
x dbnomics data imf.kr.savings
```

Obter o saldo da conta corrente da Alemanha (% do PIB)

```sh
x dbnomics data imf.de.ca
```

Obter a quota da China no PIB mundial (base PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

Obter o deflator do PIB dos EUA

```sh
x dbnomics data imf.us.gdp.deflator
```

Obter a dívida líquida do Japão (% do PIB)

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

Obter a taxa de crescimento do PIB da UE

```sh
x dbnomics data imf.eu.gdp.growth
```

Obter a taxa de inflação do G7

```sh
x dbnomics data imf.g7.inflation
```

Obter o IPC dos EUA (BLS mensal)

```sh
x dbnomics data bls.cpi
```

Obter a taxa de câmbio EUR/USD

```sh
x dbnomics data bis.eur
```

Obter a taxa de juro diretora do Fed

```sh
x dbnomics data bis.rate.us
```

Obter o preço do ouro (Banco Mundial anual)

```sh
x dbnomics data wb.gold
```

Comparar o IPC dos EUA/Alemanha/Japão (WEO do FMI anual)

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

Comparar receitas, despesas e financiamento líquido concedido dos EUA (% do PIB)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

Comparar a curva de rendimentos dos Treasuries dos EUA

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

Comparar o PIB PPP da China/EUA/Japão (paridade do poder de compra)

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

Listar todos os aliases predefinidos

```sh
x dbnomics alias
```

Listar todos os sufixos de indicador do WEO do FMI

```sh
x dbnomics code weoseries
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x dbnomics provider](/pt-pt/mod/dbnomics/provider.md) | Consultar providers de dados |
| [x dbnomics dataset](/pt-pt/mod/dbnomics/dataset.md) | Consultar conjuntos de dados |
| [x dbnomics series](/pt-pt/mod/dbnomics/series.md) | Consultar séries temporais |
| [x dbnomics search](/pt-pt/mod/dbnomics/search.md) | Pesquisar conjuntos de dados em texto integral |
| [x dbnomics lastupdate](/pt-pt/mod/dbnomics/lastupdate.md) | Listar conjuntos de dados e providers atualizados recentemente |
| [x dbnomics index](/pt-pt/mod/dbnomics/index.md) | Gerar e consultar o índice local de conjuntos de dados |
| [x dbnomics alias](/pt-pt/mod/dbnomics/alias.md) | Ver a tabela de alias predefinidos de indicadores |
| [x dbnomics data](/pt-pt/mod/dbnomics/data.md) | Obter diretamente as observações de uma única série |
| [x dbnomics align](/pt-pt/mod/dbnomics/align.md) | Obter múltiplas séries alinhadas a um eixo temporal unificado |
| [x dbnomics code](/pt-pt/mod/dbnomics/code.md) | Ver tabelas de referência de códigos para criar aliases dinâmicos. Detalhes: x dbnomics code --help |
