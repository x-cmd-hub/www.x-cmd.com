---
url: /pt-br/mod/claw/cookbook-9.md
---

# Busca automática de notícias financeiras todo dia, com a IA dando sugestões de investimento com base nas minhas posições

Para quem investe profissionalmente, informação é dinheiro. Todo dia eles esbarram com quantidades enormes de notícias financeiras, discussões em redes sociais e relatórios de pesquisa — como filtrar com eficiência as informações realmente valiosas em vez de se afogar no ruído?

## Meu ponto de dor

Navegar manualmente em sites financeiros, Weibo, Xueqiu e contas públicas do WeChat consome muito tempo e energia com eficiência baixa. Mais crítico ainda: **informação divorciada das suas posições não significa nada**. O mesmo vento favorável de política, para quem tem posição pesada em energia nova versus uma carteira vazia, tem valores totalmente diferentes.

Eu queria um assistente que pudesse:

- Capturar em tempo real as últimas notícias financeiras das mídias que sigo
- Combinar com minhas posições em ações e meus hábitos de investimento
- Analisar automaticamente sentimento e indicadores técnicos
- Gerar recomendações de investimento, enviadas para minha planilha do Feishu

## Minha solução

Com a integração do x claw com plataformas de IM e a capacidade de execução do AI Agent, montei um **assistente automatizado de pesquisa de investimentos**.

::::ul
:::li Coleta de dados
Por meio de tarefas agendadas, captura automaticamente os pontos quentes do mercado no X, Reddit e Xueqiu antes da abertura, todos os dias
:::

:::li Análise pela IA
Deixa a IA filtrar as notícias ligadas às minhas posições (energia nova, semicondutores, consumo), descartando o ruído irrelevante
:::

:::li Geração de recomendações de investimento
A IA combina sentimento e padrões técnicos e dá recomendações em níveis: "vale uma olhada mais de perto / acompanhar / ignorar por enquanto"
:::

:::li Arquivo no Feishu
Os resultados finais são gravados automaticamente na tabela multidimensional do Feishu, com nome da ação, descrição do evento, nota de sentimento e ação recomendada
:::
::::

## Configuração principal

O x claw suporta várias plataformas de IM. Veja a [Integração com o Telegram](/pt-br/mod/claw/2-en.md) para a configuração básica.

### Configurar o motor do AI Agent

```bash
x agent --cfg zero_harness=claude
```

### Configurar a tarefa agendada de captura
Use o cron do sistema ou o agendamento de tarefas do x claw para disparar a captura e a análise às 9h da manhã, todos os dias, antes da abertura do mercado
