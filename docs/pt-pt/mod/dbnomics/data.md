---
url: /pt-pt/mod/dbnomics/data.md
---
# x dbnomics data

Obter diretamente as observações de uma única série


::: tip
Apenas é suportada uma única série. Usa align para várias séries.
:::

::: tip
Sem a opção de formato, os terminais interativos abrem o csv app; pipe ou redirecionamento produz TSV.
:::

::: tip
Aliases: IDs sem / correspondem primeiro aos padrões dinâmicos e depois à tabela de aliases. Vê x dbnomics --help
:::


## Exemplos

Obter a taxa de crescimento do PIB da China; num terminal interativo abre o csv app, com pipe a saída é TSV

```sh
x dbnomics data imf.cn.gdp.growth
```

Formato CSV: PIB dos EUA, adequado para importação em base de dados, folhas de cálculo ou scripts

```sh
x dbnomics data --csv imf.us.gdp
```

Formato TSV: taxa de crescimento do PIB da Tailândia, adequada para pipe com awk/grep

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

Formato JSON: PIB per capita da Índia, resposta completa da API para uso programático

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] Taxa de desemprego da Coreia

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] Taxa de inflação do Japão

```sh
x dbnomics data imf.jp.inflation
```

[IMF] Inflação subjacente dos EUA (excl. alimentos e energia)

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] Hiato do produto dos EUA

```sh
x dbnomics data imf.us.output.gap
```

[IMF] Dívida pública dos EUA (% do PIB)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] Receita do governo do Japão (% do PIB)

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] Despesa pública da Alemanha (% do PIB)

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] Financiamento líquido concedido pelo governo dos EUA (% do PIB)

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] Emprego nos EUA (milhões)

```sh
x dbnomics data imf.us.employment
```

[IMF] População da China (milhões)

```sh
x dbnomics data imf.cn.population
```

[IMF] Taxa de poupança nacional do Japão (% PIB)

```sh
x dbnomics data imf.jp.savings
```

[IMF] Taxa de investimento da Coreia (% PIB)

```sh
x dbnomics data imf.kr.investment
```

[IMF] Saldo comercial da Alemanha (% PIB)

```sh
x dbnomics data imf.de.ca
```

[IMF] Crescimento das exportações dos EUA

```sh
x dbnomics data imf.us.exports
```

[IMF] Crescimento das importações da China

```sh
x dbnomics data imf.cn.imports
```

[IMF] Crescimento das exportações de bens dos EUA

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] Deflator do PIB dos EUA

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] Quota da China no PIB mundial (PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] PIB real per capita dos EUA em PPP (int. $ de 2017)

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] Dívida líquida do governo dos EUA (% PIB)

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] Saldo fiscal do governo dos EUA (% PIB)

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] Nível do índice do CPI subjacente dos EUA

```sh
x dbnomics data imf.us.cpi.core
```

[BIS FX] Taxa de câmbio EUR/USD

```sh
x dbnomics data bis.eur
```

[BIS FX] Taxa de câmbio CNY/USD

```sh
x dbnomics data bis.cny
```

[BIS Rate] Taxa de juro diretora do Fed

```sh
x dbnomics data bis.rate.us
```

[BIS Rate] Taxa de juro diretora do BCE

```sh
x dbnomics data bis.rate.eu
```

[BIS Rate] Taxa de juro diretora do Banco do Japão

```sh
x dbnomics data bis.rate.jp
```

[BLS] CPI dos EUA mensal

```sh
x dbnomics data bls.cpi
```

[BLS] Taxa de desemprego dos EUA mensal

```sh
x dbnomics data bls.unemployment
```

[BLS] Emprego não agrícola dos EUA mensal

```sh
x dbnomics data bls.payrolls
```

[FED] Rendimento do Tesouro dos EUA a 10 anos

```sh
x dbnomics data fed.10y
```

[FED] Rendimento do Tesouro dos EUA a 2 anos

```sh
x dbnomics data fed.2y
```

[WB] Preço do ouro anual

```sh
x dbnomics data wb.gold
```

[WB] Preço anual do petróleo bruto

```sh
x dbnomics data wb.oil
```

[WB] Preço anual do cobre

```sh
x dbnomics data wb.copper
```

[ID completo] PIB da Coreia

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## Utilização

```sh
x dbnomics data [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da série ou alias (apenas uma série) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--csv` | Saída em formato CSV |
| `--tsv` | Saída em formato TSV |
| `--json` | Saída em formato JSON |
| `--raw` | Resposta JSON em bruto da API |
| `--limit` | Número de observações a devolver |
| `--offset` | Número de observações a ignorar |
