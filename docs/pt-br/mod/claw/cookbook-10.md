---
url: /pt-br/mod/claw/cookbook-10.md
---

# Servidor fora do ar? O x claw analisa a causa raiz na hora e envia para o Feishu

Para SREs, engenheiros de DevOps ou desenvolvedores independentes que cuidam da estabilidade de servidores, nada é pior do que receber um alerta às 3h da manhã ou ter um serviço fora do ar sem nenhuma pista de por onde começar a depurar. O monitoramento tradicional é ou tarde demais — os usuários já foram afetados — ou traz alertas pobres demais para dar qualquer contexto útil.

## Sistema de monitoramento e alertas com IA

Com o x claw, você transforma o Feishu em um **hub de monitoramento inteligente** — deixando o x claw vigiar seus sistemas e analisar os problemas.

::::ul
:::li Detecção automática de anomalias
Um script em segundo plano roda no seu servidor; o x claw monitora continuamente CPU, memória, disco e os tempos de resposta da API — disparando o alerta no instante em que algo dá errado
:::

:::li Análise inteligente de logs
Assim que uma anomalia é detectada, o x claw captura as fatias de log relevantes antes e depois, chama um modelo de linguagem grande para a análise da causa raiz — determinando se é OOM, pico de tráfego ou loop infinito
:::

:::li Notificações em card rico do Feishu
O x claw compila a análise em um card estruturado: serviço afetado, timestamp, mensagem de erro principal, a conclusão do x claw e a ação recomendada — tudo de relance
:::

:::li Controle remoto pelo celular
Quando o alerta dispara, não é preciso abrir um notebook — basta responder com um comando ou tocar num botão no grupo do Feishu para disparar um script no servidor e reiniciar ou fazer outra operação
:::
::::

## Configuração principal

O x claw suporta várias plataformas de IM. Veja o [AI Agent do Feishu](/pt-br/mod/claw/2-cn.md) para a configuração básica.

## Resultados

**Tempo de resposta a falhas: horas → minutos**

1. Ocorre um OOM — o x claw detecta em até 30 segundos
2. O x claw captura os logs relevantes e analisa: a alta concorrência causou o estouro de memória
3. O grupo do Feishu recebe um card de alerta rico com o contexto completo e o plano de ação
4. O SRE resolve pelo celular com um toque para reiniciar; o serviço se recupera em 2 minutos

**Segurança com humans no loop**

- O x claw faz a análise, os humanos tomam a decisão final — evitando o risco de corrupção de dados de reinícios automáticos às cegas
- Todas as operações remotas são registradas no grupo — rastreáveis e auditáveis
