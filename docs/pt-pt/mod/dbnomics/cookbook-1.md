---
url: /pt-pt/mod/dbnomics/cookbook-1.md
---

# O OpenClaw fica short em dados económicos? Resolve com o x dbnomics

Tu pedes ao OpenClaw para analisar a inflação dos EUA. Ele devolve uma resposta longa — raciocínio afiado, lógica impecável — mas no momento em que chega aos números de verdade, começa a hesitar.

Não é que ele não tenha a capacidade. Tu estás a pedir algo em que ele é fundamentalmente ruim: caçar dados espalhados pela internet. Os dados económicos vivem em quase cem plataformas: o CPI é do BLS, o crescimento do PIB está enterrado no FMI, as taxas de câmbio se escondem no BIS. Cada fonte tem o seu formato, as suas definições, o seu ritmo de publicação. É claro que o OpenClaw consegue escrever scripts para raspar tudo isso — mas pense bem: tu pedirias a um analista de ponta para passar a maior parte do tempo copiando e colando?

O x dbnomics elimina essa etapa por completo. 96 plataformas de dados, um único ponto de entrada. Tu só dizes "compara as tendências de crescimento do PIB dos EUA, China, Japão e Alemanha na última década". Não se preocupe com qual site aloja os dados nem com o nome de cada campo — tudo é buscado e alinhado numa única linha do tempo em segundos. O resto é com o OpenClaw.

![dbnomics1](/pt-pt/image/mod/dbnomics.1_1.webp)
![dbnomics2](/pt-pt/image/mod/dbnomics.1_2.webp)

## Início rápido

Abre o OpenClaw e envia esta mensagem. Envia uma vez e ele lembra para sempre:

```bash
Lembra-te: sempre que precisares de procurar, comparar ou analisar dados económicos, usa o x dbnomics para obtê-los.
```

Depois é só conversar como sempre:

```bash
Compare as tendências de crescimento do PIB dos EUA, China, Japão e Alemanha na última década
```

## Perguntas frequentes (FAQ)

### Q: O que é o x dbnomics?

O x dbnomics é um módulo do ecossistema x-cmd que oferece um wrapper de CLI para a plataforma de dados económicos DBnomics (API v22), com um sistema de apelidos fácil de memorizar, pensado tanto para pessoas quanto para AI Agents. É escrito em shell script, leve e sem dependências extras de runtime.

### Q: É pago? Preciso me registar?

Completamente gratuito, sem registo e sem API key. A própria plataforma DBnomics é um projeto aberto de agregação de dados. O x dbnomics só coloca por cima uma interface de linha de comandos mais amigável e o mapeamento de apelidos. Todas as requisições à API são cacheadas por 1 hora via `x ccmd`, para não sobrecarregar o servidor com requisições remotas.

### Q: Quais AI Agents são compatíveis?

Qualquer AI Agent que consiga executar comandos de shell é compatível, incluindo Claude Code, OpenClaw, Cursor, Copilot, CodeBuddy e outros. Basta o Agent chamar `x dbnomics data <alias>` ou `x dbnomics align <id1> <id2>` sempre que precisar de dados económicos. Para quem usa o OpenClaw, o prompt de uma linha deste artigo já resolve a configuração.

### Q: Quais fontes de dados estão disponíveis?

Cobre 96 providers de dados, incluindo FMI (World Economic Outlook WEO), BIS (taxas de câmbio e juros do Banco de Assuntos Internacionais), BCE (Banco Central Europeu), Banco Mundial (Indicadores de Desenvolvimento Mundial e preços de commodities), Eurostat, OCDE, UNCTAD, BLS (IPC e emprego do Escritório de Estatísticas do Trabalho dos EUA), FED (juros H.15 do Federal Reserve) e mais. Cerca de 43.000 datasets no total.

### Q: Qual a diferença para ir direto aos sites do BLS/IMF?

Três diferenças principais: (1) não é preciso memorizar URLs e formatos de ID de cada plataforma — um único apelido resolve; (2) dados de plataformas e frequências diferentes são alinhados automaticamente num eixo de tempo único — sem VLOOKUP manual; (3) três formatos de saída (CSV/TSV/JSON) que podem ser encaminhados direto para awk/Python/R ou analisados na hora dentro de uma conversa com a IA.

### Q: Como eu instalo?

O `x dbnomics` é um módulo do x-cmd. Executa `x dbnomics --help` para ver a documentação completa.

### Q: Os dados são em tempo real?

Os dados vêm da plataforma agregadora DBnomics. A frequência de atualização depende das fontes originais — indicadores mensais (como o CPI) costumam ser atualizados em 1–2 dias após a divulgação, enquanto os anuais (como o PIB) acompanham o próprio ciclo de publicação. A plataforma DBnomics não produz dados; ela apenas agrega e padroniza. Para conferir a data da última atualização de um indicador, usa `x dbnomics lastupdate`.
