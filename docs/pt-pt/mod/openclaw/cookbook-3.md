---
url: /pt-pt/mod/openclaw/cookbook-3.md
---

# Configuração 2: conecta o teu OpenClaw a software sociais 🦞

::: danger ⚠️ Alerta de segurança
OpenClaw (anteriormente Clawdbot) e os recursos relacionados a agentes podem trazer certos riscos.<br>Para evitar que os agentes saiam do controlo ou fiquem a correr continuamente, o X-CMD fornece a ferramenta de "último recurso" [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta pode funcionar como um "freio de emergência" e realizar as seguintes operações:
- Desligamento forçado: encerra imediatamente todos os processos do agente relacionados;
- Preservação de dados: arquiva os dados de memória do agente;
- Limpeza completa: apaga o diretório de execução original, eliminando o risco de recuperação automática.

Leitura relacionada: [[0201] Não usa clawdbot openclaw como root! x-cmd 0.7.15, um comando para encerrar todos os Agents em execução](https://x-cmd.com/blog/260201)
:::

Parabéns, tu chegaste à etapa final da configuração. Esta pode exigir um pouco de paciência.

O núcleo do OpenClaw é o **Gateway**. Independentemente do software ao qual tu se conectar, todas as informações acabarão convergindo e serão processadas por esse gateway.

Para facilitar os primeiros passos, recomendamos começar pelo WhatsApp e pelo Telegram; se tu estiveres a aceder da China continental, então o Feishu (Lark) e o WeChat Work são recomendados.

## 1. Guia de escolha de plataforma social

Do ponto de vista da facilidade de uso e da riqueza de recursos, fizemos uma comparação horizontal dos canais mais populares:

| Software social | Dificuldade de configuração | Servidor próprio | Observações |
| --- | --- | --- | --- |
| **WhatsApp** | ⭐ (Lê para usar) | Não necessário | Este é o método de configuração mais simples -- Nota: Não disponível na China continental |
| **Telegram** | ⭐⭐ (Requer configuração do bot) | Não necessário | Depois que este bot for configurado, tu poderás derivar muito mais formas de brincar com o x-cmd e outros agentes depois, altamente recomendado -- Nota: Não disponível na China continental |
| **Discord** | ⭐⭐⭐ (Modo desenvolvedor) | Não necessário | Requer criar uma aplicação no Discord, obter um token de Bot e configurá-lo de acordo |
| **Feishu (Lark)** | ⭐⭐⭐ | Não necessário | Requer instalar plugins e fazer a configuração do backend. Este é o melhor método de configuração na China continental, altamente recomendado |
| **WeChat Work** | ⭐⭐⭐⭐ | **Necessário** | Requer configuração do backend, o que é mais complexo |
| **iMessage** | ⭐⭐⭐ | Não necessário | Nota: tu precisas de duas contas iMessage para concluir a configuração |

![Create a bot application](/pt-pt/image/mod/openclaw.5_2.webp)

Criamos tutoriais para as aplicações mais usadas:

- [Conectar ao WhatsApp](/pt-pt/mod/openclaw/cookbook-4.md)
- [Conectar ao Telegram](/pt-pt/mod/openclaw/cookbook-5.md)
- [Conectar ao Feishu (Lark)](/pt-pt/mod/openclaw/cookbook-6.md)

Nossos tutoriais são atualizados continuamente. Escolhe o método que combine com ti. Mais métodos de ligação de software serão atualizados mais adiante.

## 2. Conceitos básicos: as "regras não escritas" que tu precisas conhecer

Antes de começar a configurar, compreende a seguinte lógica de design do OpenClaw:

### 🔒 Pairing seguro

Para evitar que o teu bot seja incomodado por desconhecidos, o OpenClaw ativa o **modo de pairing** por defeito.

*   **Primeiro contacto**: quando tu envias uma mensagem ao bot pela primeira vez num canal novo (ex.: Telegram), ele retorna um código de pairing.
*   **Confirmação de autorização**: tu precisas executar `openclaw pairing approve <channel> <code>` na máquina host do OpenClaw para estabelecer a ligação.

![Secure Pairing](/pt-pt/image/mod/openclaw.5_4.webp)

### 🤖 Conversas independentes vs. isolamento de chat em grupo

*   **Mensagens privadas (DMs)**: por defeito, elas partilham a sessão `main` do Agent.
*   **Chats em grupo (Groups)**: cada grupo tem um ID de sessão independente para evitar confusão de contexto.
*   **Resposta a menção**: em chats em grupo, o OpenClaw normalmente precisa de ser **mencionado com @** para responder, evitando spam.

## Perguntas frequentes

### Q1: Posso escolher apenas um software social?

Não, tu podes configurar vários softwares sociais. O OpenClaw chama cada ligação com um software social diferente de canal.

### Q2: Por que meu bot não está a responder-me?

Diagnostique na seguinte ordem:

1.  **Executa `openclaw doctor`**: esta é a melhor ferramenta de autodiagnóstico e encontra a maioria dos erros de configuração.
2.  **Verifica a intent**: se for Discord, vê se o Message Content Intent está ativado.
3.  **Verifica o pairing**: vê se o terminal está a aguardar tu digitar `pairing approve`.

### Q3: Posso usar sem configurar software sociais?

Sim, tu podes enviar mensagens ao bot diretamente pelo backend do OpenClaw. No entanto, tu precisas configurar uma palavra-passe e, se estiveres numa rede pública ou insegura, é melhor configurar o SSL. Consulta a Configuração 1 para detalhes.
