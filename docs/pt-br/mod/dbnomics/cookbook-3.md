---
url: /pt-br/mod/dbnomics/cookbook-3.md
---

# Sem API key — um comando para dar um cérebro econômico ao seu Agent

Você está adicionando capacidade de análise de dados econômicos ao seu agent. Ele precisa responder perguntas como "Que impacto teria um corte de 50 pontos-base na taxa do Fed sobre as moedas dos mercados emergentes?"

Você precisa de uma fonte de dados econômicos. Algumas opções comuns:

- **API da Bloomberg**: começa em US$ 20.000/ano. Os dados mais completos, mas fora do alcance de times pequenos.
- **API do FRED**: gratuita, mas exige preencher um formulário e esperar dias pela aprovação da key. E os dados são voltados para os EUA.
- **Scraping caseiro dos sites do FMI / BIS / BCE**: cada plataforma tem um formato diferente. Parsear, limpar e alinhar os eixos de tempo — tudo isso você mesmo escreve.

Nenhuma delas é ideal. Caras demais, lentas demais ou com código de cola demais.

## DBnomics

O x dbnomics segue outro caminho. A própria DBnomics é uma plataforma aberta de agregação de dados — sem paywall, sem cadastro, sem API key. 96 plataformas de dados e 43.000 datasets, tudo com acesso aberto. O x dbnomics embrulha uma CLI em volta dela, comprimindo em um único comando o trabalho de encontrar dados, puxar dados e alinhar eixos de tempo.

Para quem desenvolve, isso significa três coisas.

### Nenhuma autenticação para gerenciar

Nenhuma API key para pedir, nenhum token para renovar, nenhum formulário de cadastro para preencher. Se o seu agent consegue rodar um shell, ele consegue obter dados.

### Nenhum código de cola para escrever

A saída vem direto em CSV ou JSON — não é preciso parsear o formato de resposta específico de cada plataforma. Várias séries com eixos de tempo diferentes? O `align` alinha e preenche as lacunas com null. Nenhuma lógica de merge customizada é necessária.

### Os agents podem explorar os dados por conta própria

Dê ao seu agent acesso a `x dbnomics search` e `x dbnomics index ls`, e ele passa a buscar datasets, localizar indicadores e trazer resultados sozinho. Você não precisa enumerar beforehand cada indicador disponível.

Bloomberg é caro demais, FRED é lento demais, scraping caseiro é doloroso demais. O x dbnomics preenche exatamente essa lacuna — uma camada de dados econômicos que não exige key.

---

## Perguntas frequentes (FAQ)

### Q: É grátis — a qualidade dos dados é confiável?

Os dados vêm de instituições oficiais como FMI, BIS, BCE e Banco Mundial. A DBnomics é uma das maiores plataformas abertas de agregação de dados econômicos do mundo, amplamente usada na academia e no mercado financeiro. O x dbnomics apenas padroniza e faz cache — não altera os dados originais.

### Q: Com que frequência os dados são atualizados?

Depende da fonte original dos dados. Indicadores mensais (CPI, emprego) costumam ser atualizados em 1–2 dias após a divulgação. Os anuais acompanham o próprio ciclo de publicação. Use `x dbnomics lastupdate` para conferir a atualização mais recente.

### Q: Qual a diferença para usar a REST API da DBnomics diretamente?

O x dbnomics acrescenta três camadas sobre a API:

1. Sistema de apelidos — `bls.cpi` em vez de `BLS/cu/CUSR0000SA0`, o que facilita a compreensão e a memorização por parte dos agents;
2. O comando `align` alinha automaticamente o eixo de tempo de várias séries, sem precisar de lógica de merge customizada;
3. Cache interno de 1 hora, para que requisições idênticas não batam repetidamente na API remota.

### Q: Como eu digo ao Agent quais dados estão disponíveis?

Abordagem simples: coloque a saída de `x dbnomics alias` no prompt de sistema — o agent vê a lista completa de apelidos e sabe o que pode consultar. Abordagem avançada: dê ao agent acesso a `x dbnomics search` e `x dbnomics index ls` para ele explorar sob demanda.
