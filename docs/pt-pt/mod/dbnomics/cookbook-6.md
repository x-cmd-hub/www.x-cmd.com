---
url: /pt-pt/mod/dbnomics/cookbook-6.md
---

# Codex — consultar as taxas de juros dos bancos centrais do mundo

"O banco central da China cortou juros recentemente?" — responder a isso exige procurar o histórico das taxas dos bancos centrais para ver se houve alguma redução por aqui. Antes, era preciso entrar no site do banco central para vasculhar comunicados ou conferir os dados manualmente no site do BIS.

É só dizer ao Codex, e o `x dbnomics` entrega a resposta direto.

## Início rápido

```bash
Use o x dbnomics para conferir se o banco central da China cortou juros recentemente — preciso entender as últimas tendências da política monetária
```

O Codex procura o histórico das taxas do banco central chinês pelo apelido `bis.rate.cn` e analisa se houve ajustes recentes. Se houve um corte recente, o Codex marca o momento e a magnitude de cada corte; se não houve, ele informa "sem mudanças nos últimos X meses".

## Perguntas frequentes (FAQ)

### Q: Como uso os apelidos de taxa dos bancos centrais do BIS?

O formato é `bis.rate.<country code>`:

- `bis.rate.us` — taxa de política do Fed
- `bis.rate.cn` — taxa de política do PBOC
- `bis.rate.eu` — taxa de política do BCE
- `bis.rate.jp` — taxa de política do BOJ
- `bis.rate.gb` — taxa de política do Bank of England

Consulta todos os códigos dos bancos centrais: `x dbnomics code cbpol`

### Q: Que informações específicas o Codex entrega?

Para a pergunta "o banco central cortou juros?", o Codex entrega:
- **Gráfico de tendência das taxas** — a série temporal das taxas do banco central nos últimos 1-2 anos
- **Ajusta mais recente** — momento e magnitude (por exemplo, "corte de 10 pontos-base em setembro de 2024")
- **Nível atual da taxa** — o valor mais recente
- **Julgamento da tendência** — por exemplo, "sem mudanças nos últimos seis meses"

### Q: Posso comparar com outros bancos centrais?

Sim:
- "Usa o x dbnomics para conferir se o Fed elevou os juros recentemente"
- "Usa o x dbnomics para comparar as tendências de juros dos EUA e da China nos últimos três anos"
- "Usa o x dbnomics para ver quando o banco central do Japão encerrou os juros negativos"

Usa o comando `align` para comparar as taxas de vários países:

```bash
x dbnomics align bis.rate.us bis.rate.cn bis.rate.eu
```

### Q: Que outros dados o BIS oferece?

O BIS também oferece dados de câmbio no formato `bis.<currency code>`:
- `bis.eur` — câmbio EUR/USD
- `bis.cny` — câmbio CNY/USD
- `bis.jpy` — câmbio JPY/USD

### Q: Com que frequência os dados de taxa são atualizados?

São atualizados depois de cada reunião de política do banco central. O Fed tem 8 reuniões do FOMC por ano (mais ou menos a cada 6-8 semanas), o BCE cerca de 8-10 e o Banco Popular da China cerca de 10-12.
