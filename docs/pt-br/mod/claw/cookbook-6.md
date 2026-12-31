---
url: /pt-br/mod/claw/cookbook-6.md
---

# Conta pública automatizada no WeChat: a IA cuida da pesquisa de temas e da publicação, economizando 2 horas por dia

Para quem tem uma conta pública no WeChat e precisa postar todo dia, não usar IA significa navegar por X, Reddit, GitHub, Weibo, Zhihu, Xiaohongshu e Bilibili várias vezes ao dia para filtrar tendências valiosas e pensar em ângulos e títulos. Esse processo consumia de 2 a 3 horas, tirando tempo dos projetos em si e da exploração de produtos.

## Pipeline automatizado de conteúdo

Com o x claw, você monta um **pipeline automatizado de conteúdo**. Por exemplo, crie três bots no Feishu e adicione-os ao mesmo chat de grupo, cada um com seu próprio workspace:

::::ul
:::li Bot de Temas (1 Agent, 3 Skills)
A primeira IA captura as tendências mais recentes do X, Reddit e GitHub, filtrando por palavras-chave de tema (IA, energia nova, consumo etc.)

- **Info Crawl Skill**: captura as tendências mais recentes do X, Reddit e GitHub
- **Topic Filter Skill**: gera TOP10 temas que valem a pena acompanhar, com descrição do evento, ângulo central e título recomendado
- **Quality Audit Skill**: aplica uma metodologia fixa para auditar os temas, descartando ângulos pouco originais ou desatualizados
:::

:::li Bot de Geração de Artigos
A segunda IA atua como um "editor", gerando rascunhos completos de artigos a partir da lista de temas e do estilo de escrita
:::

:::li Bot de Publicação
A terceira IA usa o Agent Browser para entrar automaticamente na plataforma de contas públicas do WeChat e publicar os artigos gerados como rascunhos
:::
::::

O resultado final são **artigos de conta pública do WeChat prontos para publicar**.

## Configuração principal

O x claw suporta várias plataformas de IM. Veja o [AI Agent do Feishu](/pt-br/mod/claw/2-cn.md) para a configuração básica.
