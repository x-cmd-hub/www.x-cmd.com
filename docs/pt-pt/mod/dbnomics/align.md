---
url: /pt-pt/mod/dbnomics/align.md
---
# x dbnomics align

Obter múltiplas séries alinhadas a um eixo temporal unificado


::: tip
Sem uma flag de formato, terminais interativos abrem csv app; por pipe ou redirecionamento a saída é TSV.
:::

::: tip
Usa internamente a API JSON (align_periods=1) para alinhamento real; valores ausentes são preenchidos com null.
:::

::: tip
Alinhe em conjunto séries do mesmo provedor e com a mesma frequência para evitar valores null em excesso.
:::

::: tip
Veja x dbnomics --help para os métodos de busca de alias e ID completo
:::


## Exemplos

Comparar CPI dos EUA/Alemanha/Japão; terminal interativo abre csv app, por pipe a saída é TSV

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

Formato CSV: comparar o PIB dos EUA/China, adequado para importação em banco de dados, planilhas ou scripts

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

Formato TSV: comparar a curva de juros dos Treasuries dos EUA, adequado para pipe com awk/grep

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

Formato JSON: comparar CPI dos EUA/China/Alemanha, resposta completa da API para uso programático

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

Comparar CPI e PPI dos EUA (BLS mensal)

```sh
x dbnomics align bls.cpi bls.ppi
```

Comparar o crescimento do PIB da China/Alemanha/Japão (IMF anual)

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

Comparar o crescimento do PIB da China/Índia/Vietnã (Ásia emergente)

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

Comparar receitas e despesas do governo dos EUA (% PIB)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Comparar a dívida pública dos EUA/Japão/Alemanha (% PIB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

Comparar o PIB em PPP dos EUA/China/Índia

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

Comparar o PIB per capita em PPP dos EUA/Singapura/Coreia

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

Comparar as taxas de juros da política do Fed, do BCE e do Banco do Japão

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

Comparar a taxa de desemprego dos EUA/Alemanha/França

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

Comparar a taxa de poupança nacional dos EUA/Japão/Alemanha (% PIB)

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

Comparar a inflação subjacente dos EUA/Alemanha

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

Comparar o saldo comercial dos EUA/Alemanha/Japão (% PIB)

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

Comparar a quota do PIB mundial dos EUA/China/Índia (PPP)

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

Comparar dívida pública bruta vs líquida dos EUA (% do PIB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

Comparar crescimento das exportações e importações de bens dos EUA

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

Comparar tendências das taxas de câmbio EUR/CNY/JPY

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

Comparar tendências dos preços do ouro/petróleo/cobre

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

Comparar o crescimento do PIB da UE/EUA/ASEAN

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

Comparar inflação em economias avançadas vs emergentes

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

Comparar desemprego na UE/EUA/área do euro

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

Curva de Phillips: inflação dos EUA vs desemprego

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

Lei de Okun: crescimento do PIB dos EUA vs desemprego

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

Crescimento dos BRICS: crescimento do PIB da China/Brasil/Índia/Rússia

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

Curva de Beveridge: desemprego nos EUA vs vagas abertas

```sh
x dbnomics align bls.unemployment bls.jolts
```

Sustentabilidade fiscal: dívida, receita e despesa dos EUA (% do PIB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Dívida soberana: dívida pública de Itália/Grécia/Espanha/Alemanha (% do PIB)

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

Balanço S-I: poupança vs investimento dos EUA (% do PIB)

```sh
x dbnomics align imf.us.savings imf.us.investment
```

Dinâmica do comércio: crescimento das exportações e importações dos EUA

```sh
x dbnomics align imf.us.exports imf.us.imports
```

Competitividade exportadora: crescimento das exportações da Alemanha/China/Japão

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

Crescimento impulsionado por investimento: crescimento do PIB vs taxa de investimento da Coreia

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

Prémio de prazo: diferencial dos Treasuries dos EUA a 10 vs 30 anos

```sh
x dbnomics align fed.10y fed.30y
```

Panorama económico global: quota do PIB mundial da China/EUA/UE/Japão (FMI PPP)

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

Mercado de trabalho transatlântico: desemprego nos EUA/Reino Unido/França

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

Desequilíbrios globais: saldo da conta corrente de EUA/China/Alemanha/Japão

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

Metais preciosos: tendências de preços do ouro vs prata

```sh
x dbnomics align wb.gold wb.silver
```

Ciclo das matérias-primas: preços do petróleo vs cobre (barómetro do ciclo económico)

```sh
x dbnomics align wb.oil wb.copper
```

EUA vs mundo: PIB dos EUA vs crescimento global

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

Inflação emergente: América Latina/Oriente Médio/África

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

PIB pela abordagem pelas despesas: consumo/investimento/exportações/importações da Alemanha em CSV para planilhas (Eurostat anual)

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

PIB pela abordagem pela produção: valor acrescentado da Alemanha por setor em CSV para planilhas (agricultura/indústria/construção/serviços, Eurostat anual)

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

PIB pela abordagem pelas despesas: PIB e consumo dos EUA em CSV para planilhas (OCDE anual, USD)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

PIB pela abordagem pelas despesas: PIB e consumo da China em CSV para planilhas (OCDE anual, CNY)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

PIB pela abordagem pelas despesas: consumo/investimento/exportações/importações da China em % do PIB em CSV (UNCTAD anual)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

PIB pela abordagem pelas despesas: consumo/investimento/exportações/importações do Japão em % do PIB em CSV (UNCTAD anual)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

PIB pela abordagem pelas despesas: consumo/investimento/exportações/importações da Europa em % do PIB em CSV (UNCTAD anual)

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

PIB pela abordagem pelas despesas: consumo/investimento/exportações/importações dos EUA em % do PIB em CSV (UNCTAD anual)

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

PIB pela abordagem pela produção: mineração/serviços/agricultura/outros da China em % do PIB em CSV (UNCTAD anual, soma=100%)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

PIB pela abordagem pela produção: indústria/serviços/agricultura/outros da França em % do PIB em CSV (UNCTAD anual, soma=100%)

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

PIB pela abordagem pela produção: indústria/serviços/agricultura/outros dos EUA em % do PIB em CSV (UNCTAD anual, soma=100%)

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

PIB pela abordagem pela produção: indústria/serviços/agricultura/outros do Japão em % do PIB em CSV (UNCTAD anual, soma=100%)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

PIB pela abordagem pela produção: indústria/serviços/agricultura/outros da Alemanha em % do PIB em CSV (UNCTAD anual, soma=100%)

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## Utilização

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Primeiro ID da série ou alias |
| `#2` | Segundo ID da série ou alias |
| `#n` | IDs ou aliases de séries adicionais (mesmo provedor e frequência recomendados) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--csv` | Saída em formato CSV (padrão) |
| `--tsv` | Saída em formato TSV |
| `--json` | Saída em formato JSON |
| `--raw` | Resposta JSON bruta da API |
| `--limit` | Número de observações a retornar |
| `--offset` | Número de observações a omitir |
