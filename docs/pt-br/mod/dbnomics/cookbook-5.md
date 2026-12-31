---
url: /pt-br/mod/dbnomics/cookbook-5.md
---

# Codex — acompanhar as últimas divulgações de dados econômicos

Os dados econômicos seguem um ritmo fixo — o BLS publica o IPC no começo de cada mês, o FMI divulga o WEO duas vezes por ano e os bancos centrais atualizam as taxas de juros depois de cada reunião de política. Mas cada instituição tem seu próprio calendário, e é impossível lembrar de todos.

Deixe o Codex acompanhar isso para você com o `x dbnomics`.

## Início rápido

```bash
Use o x dbnomics para verificar quais dados econômicos importantes foram divulgados recentemente — preciso acompanhar os últimos acontecimentos da macroeconomia
```

O Codex devolve uma lista de datasets atualizados recentemente, com o nome da fonte, o horário de divulgação e o escopo de cobertura. Se algum dado importante de PIB, IPC ou taxa de juros acabou de ser divulgado, o Codex puxa direto e informa os números-chave, por exemplo "o crescimento do PIB dos EUA no 3º tri de 2024 foi de 2,8%".

## Perguntas frequentes (FAQ)

### Q: Como uso o comando lastupdate?

```bash
x dbnomics lastupdate
```

Devolve uma lista de datasets atualizados recentemente, com o nome da fonte (provider), o horário de divulgação e o escopo de cobertura.

### Q: Quais fontes de dados o Codex acompanha?

Por padrão, ele acompanha as mais importantes:
- **IMF WEO** — normalmente divulgado em abril e outubro
- **BLS** — dados de emprego e inflação dos EUA, divulgados na primeira sexta-feira de cada mês
- **FED** — decisões de juros, divulgadas depois de cada reunião do FOMC
- **Banco Mundial** — preços de commodities, atualizados semanalmente
- **BIS** — juros dos bancos centrais do mundo, atualizados depois de cada reunião de política monetária

Você também pode pedir ao Codex que foque em uma fonte específica, por exemplo "use apenas o x dbnomics para acompanhar as atualizações do FMI".

### Q: Como eu sou avisado quando sai dado novo?

Diga ao Codex regras específicas:
- "Use o x dbnomics para acompanhar os dados de IPC do BLS e me avise após cada divulgação"
- "Me avise imediatamente quando o WEO do FMI for publicado"
- "Quando saírem os resultados da reunião do Federal Reserve, use o x dbnomics para analisar as mudanças de juros"

### Q: Há alguma demora nas atualizações dos dados?

A plataforma DBnomics sincroniza as atualizações em algumas horas depois que os dados originais são publicados. Se você consultar logo em seguida, pode ver "dados ainda não atualizados" — tente de novo mais tarde.

### Q: Posso acompanhar apenas países específicos?

Sim. Diga ao Codex "use apenas o x dbnomics para acompanhar as divulgações de dados da China e dos EUA" e ele filtra as atualizações dos outros países.
