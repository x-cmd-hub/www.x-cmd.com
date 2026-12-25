---
url: /pt-pt/mod/dbnomics/cookbook-2.md
---

# x dbnomics: comprima a caça e a limpeza de dados num único comando

Tu queres descobrir se a inflação dos EUA está realmente a esfriar e se o mercado de trabalho está a enfraquecer. Precisa de quatro dados: CPI, taxa de desemprego, vagas abertas e o rendimento do Treasury de 10 anos.

Quatro dados, quatro sites diferentes, quatro formatos diferentes. Alguns são mensais, outros anuais. Tu acabas fazendo ginástica de VLOOKUP no Excel só para colocar tudo na mesma linha do tempo. Só o preparo dos dados leva mais de meia hora.

O x dbnomics resolve isso com um único comando `align` — ele procura tudo de uma vez e alinha os eixos de tempo automaticamente, preenchendo valores ausentes entre frequências diferentes. O que eram 40 minutos de Bragg-picking com dados agora leva 30 segundos.

## Início rápido

```bash
# Consultar um único indicador
x dbnomics data bls.cpi --csv

# Alinhar vários indicadores
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# Gravar num ficheiro
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > weekly-report.csv
```

---

## Perguntas frequentes (FAQ)

### Q: Qual a diferença entre align e data?

O `data` procura uma única série. O `align` procura várias séries ao mesmo tempo e alinha os eixos de tempo automaticamente — quando as fontes têm granularidades diferentes (mensal, trimestral, anual), o servidor unifica tudo e preenche os valores ausentes. Usa o `align` em qualquer análise comparativa.

### Q: E se os dados de sites diferentes tiverem frequências diferentes?

O align resolve isso automaticamente. Por exemplo, o CPI do BLS é mensal e o preço do ouro do WB é anual — depois do alinhamento, tudo é unificado no mensal e os meses sem dado anual são preenchidos com null.

### Q: Quais apelidos prontos para usar existem?

Inflação (`bls.cpi`, `imf.us.inflation`), Crescimento (`imf.cn.gdp.growth`), Emprego (`bls.unemployment`, `bls.payrolls`), Juros (`fed.10y`, `bis.rate.us`), Câmbio (`bis.eur`, `bis.cny`), Commodities (`wb.gold`, `wb.oil`), Fiscal (`imf.us.gov.debt.gdp`). Executa `x dbnomics alias` para a lista completa.

### Q: Posso executar isso de forma agendada?

Sim. Põe o comando `align` no crontab para executar periodicamente, grave o resultado num caminho fixo e combina com scripts de Excel ou Python para gerar gráficos automaticamente.

### Q: Como eu encontro os dados de que preciso?

`x dbnomics search "GDP"` para pesquisa de texto completo → `x dbnomics dataset ECB` para navegar nos datasets → `x dbnomics series ECB MIR` para inspecionar uma série específica → achando um ID utilizável, coloca-o no teu script.
