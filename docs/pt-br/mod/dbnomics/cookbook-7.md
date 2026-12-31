---
url: /pt-br/mod/dbnomics/cookbook-7.md
---

# Codex — contar histórias com dados de 43 mil datasets

"Ajude-me a contar uma história de dados sobre a mudança climática global" — dê um tema ao Codex e ele vasculha 43.000 datasets, escolhe os dados mais convincentes, monta uma narrativa e gera um relatório ricamente ilustrado.

Antes, esse tipo de trabalho levava um analista de dados vários dias. Agora é só dizer ao Codex o que você precisa, e o `x dbnomics` resolve.

## Início rápido

```bash
Use o x dbnomics para contar uma história de dados sobre o milagre econômico chinês nos últimos 40 anos — preciso entender os principais motores do crescimento econômico da China
```

O Codex busca sozinho dados multidimensionais, entre eles PIB, renda per capita, volume de comércio exterior e avanço da industrialização, selecionando os indicadores mais convincentes para construir a narrativa. O relatório inclui: a curva de crescimento do PIB chinês, a variação da renda per capita, a expansão da escala do comércio exterior, o avanço da industrialização nos setores-chave e traz uma interpretação textual dos dados.

## Perguntas frequentes (FAQ)

### Q: Como uso o comando search?

O `x dbnomics search` faz uma busca de texto completo em 43.000 datasets:

```bash
x dbnomics search "climate change"
x dbnomics search "population aging"
x dbnomics search "income inequality"
```

O Codex filtra as séries de dados mais representativas a partir dos resultados.

### Q: Como o Codex constrói a narrativa?

Normalmente segue esta estrutura:
1. **Introdução de contexto** — enquadra o cenário com dados macro, por exemplo "o PIB da China era de apenas US$ 191,1 bilhões em 1980"
2. **Apresentação das tendências** — revela as mudanças com dados de série temporal, como curvas de crescimento do PIB e expansão do volume de comércio exterior
3. **Análise comparativa** — compara com outros países no mesmo período, por exemplo "o crescimento do PIB da China superou de longe a média global"
4. **Insights profundos** — analisa os principais motores do crescimento, como a industrialização e a urbanização orientada por exportações

### Q: Posso escolher o estilo da narrativa?

Sim. Diga ao Codex o estilo que você quer:
- "Estilo acadêmico" — rigoroso, cheio de dados
- "Estilo de divulgação científica" — linguagem acessível ao público geral
- "Estilo jornalístico" — estrutura parecida com uma reportagem especial

### Q: Posso acrescentar minhas próprias perspectivas?

Sim. Depois que o relatório é gerado, diga ao Codex o que você quer acrescentar, por exemplo "inclua a perspectiva da transformação industrial da China", e o Codex ajusta a narrativa para incorporar a sua perspectiva.

### Q: O relatório pode ser exportado em PDF?

Sim. Use a função de impressão do navegador para exportar em PDF, ou peça ao Codex os arquivos de dados brutos para usar com outras ferramentas.
