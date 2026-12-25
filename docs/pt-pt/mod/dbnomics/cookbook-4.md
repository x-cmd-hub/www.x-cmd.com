---
url: /pt-pt/mod/dbnomics/cookbook-4.md
---

# Codex — procurar dados do WEO do FMI para trabalhos académicos

Escrever artigos de economia costuma exigir dados do WEO do FMI para os gráficos. Antes, isso significava procurar datasets no site do FMI, criar uma conta, descarregar o CSV e depois usar Python ou Excel para desenhar os gráficos. Só achar o dataset certo podia levar horas.

Agora é só dizer ao Codex o que tu precisas, e o `x dbnomics` resolve direto.

## Início rápido

```bash
Use o x dbnomics para achar os dados de crescimento do PIB dos EUA do WEO do FMI — preciso de um gráfico de série temporal para um trabalho de curso
```

O Codex usa o apelido `imf.us.gdp` para localizar direto os dados de crescimento do PIB dos EUA do WEO do FMI, gera um gráfico de linha de série temporal em padrão académico e entrega um ficheiro CSV para importar no Stata, R ou Python e seguir com a análise.

## Perguntas frequentes (FAQ)

### Q: Como uso os apelidos dinâmicos do WEO do FMI?

O formato é `imf.<country code>.<indicator suffix>`:

- `imf.us.gdp` — PIB dos EUA (USD)
- `imf.us.gdp.growth` — crescimento do PIB dos EUA (% de variação)
- `imf.us.gdp.ppp` — PIB PPP dos EUA
- `imf.cn.gdp.growth` — crescimento do PIB da China

Consulta todos os sufixos de indicador: `x dbnomics code weoseries`

Sufixos de indicador mais comuns:
- `gdp` — PIB (USD)
- `gdp.growth` — crescimento do PIB (%)
- `cpi` — IPC
- `inflation` — taxa de inflação
- `unemployment` — taxa de desemprego

### Q: O gráfico gerado atende ao padrão académico?

Sim. Os gráficos têm rótulos dos eixos, legendas e citações da fonte dos dados. Diz ao Codex "para um trabalho de curso" e ele gera conforme o padrão académico. Anotações de unidade dos dados do WEO do FMI: persons (milhões), us_dollars (bilhões), pcent_change (% de variação).

### Q: Quais software de estatística importam esses dados?

Os ficheiros CSV podem ser importados direto em:
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: abre direto

### Q: Como eu escrevo a citação?

Formato de citação sugerido: "Fonte: International Monetary Fund (IMF), World Economic Outlook (WEO) Database, acedido via plataforma DBnomics." Os ficheiros de dados gerados pelo Codex têm as informações completas de fonte.

### Q: E se eu precisar de dados de vários países para uma análise de painel?

Diz ao Codex "preciso dos dados de crescimento do PIB da China, Índia, Brasil, Rússia e África do Sul de 2000 a 2023 para uma regressão em painel" e o Codex puxa e entrega os dados no formato de painel.
