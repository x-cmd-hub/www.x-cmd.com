---
url: /pt-br/mod/openclaw/cookbook-3.md
---

# Configuração 2: conecte seu OpenClaw a softwares sociais 🦞

::: danger ⚠️ Alerta de segurança
OpenClaw (anteriormente Clawdbot) e os recursos relacionados a agentes podem trazer certos riscos.<br>Para evitar que os agentes saiam do controle ou fiquem rodando continuamente, o X-CMD fornece a ferramenta de "último recurso" [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta pode funcionar como um "freio de emergência" e realizar as seguintes operações:
- Desligamento forçado: encerra imediatamente todos os processos do agente relacionados;
- Preservação de dados: arquiva os dados de memória do agente;
- Limpeza completa: apaga o diretório de execução original, eliminando o risco de recuperação automática.

Leitura relacionada: [[0201] Não use clawdbot openclaw como root! x-cmd 0.7.15, um comando para encerrar todos os Agents em execução](https://x-cmd.com/blog/260201)
:::

Parabéns, você chegou à etapa final da configuração. Esta pode exigir um pouco de paciência.

O núcleo do OpenClaw é o **Gateway**. Independentemente do software ao qual você se conectar, todas as informações acabarão convergindo e serão processadas por esse gateway.

Para facilitar os primeiros passos, recomendamos começar pelo WhatsApp e pelo Telegram; se você estiver acessando da China continental, então o Feishu (Lark) e o WeChat Work são recomendados.

## 1. Guia de escolha de plataforma social

Do ponto de vista da facilidade de uso e da riqueza de recursos, fizemos uma comparação horizontal dos canais mais populares:

| Software social | Dificuldade de configuração | Servidor próprio | Observações |
| --- | --- | --- | --- |
| **WhatsApp** | ⭐ (Escaneie para usar) | Não necessário | Este é o método de configuração mais simples -- Nota: Não disponível na China continental |
| **Telegram** | ⭐⭐ (Requer configuração do bot) | Não necessário | Depois que este bot for configurado, você poderá derivar muito mais formas de brincar com o x-cmd e outros agentes depois, altamente recomendado -- Nota: Não disponível na China continental |
| **Discord** | ⭐⭐⭐ (Modo desenvolvedor) | Não necessário | Requer criar um aplicativo no Discord, obter um token de Bot e configurá-lo de acordo |
| **Feishu (Lark)** | ⭐⭐⭐ | Não necessário | Requer instalar plugins e fazer a configuração do backend. Este é o melhor método de configuração na China continental, altamente recomendado |
| **WeChat Work** | ⭐⭐⭐⭐ | **Necessário** | Requer configuração do backend, o que é mais complexo |
| **iMessage** | ⭐⭐⭐ | Não necessário | Nota: você precisa de duas contas iMessage para concluir a configuração |

![Create a bot application](/pt-br/image/mod/openclaw.5_2.webp)

Criamos tutoriais para os aplicativos mais usados:

- [Conectar ao WhatsApp](/pt-br/mod/openclaw/cookbook-4.md)
- [Conectar ao Telegram](/pt-br/mod/openclaw/cookbook-5.md)
- [Conectar ao Feishu (Lark)](/pt-br/mod/openclaw/cookbook-6.md)

Nossos tutoriais são atualizados continuamente. Escolha o método que combine com você. Mais métodos de conexão de softwares serão atualizados mais adiante.

## 2. Conceitos básicos: as "regras não escritas" que você precisa conhecer

Antes de começar a configurar, entenda a seguinte lógica de design do OpenClaw:

### 🔒 Pairing seguro

Para evitar que seu bot seja incomodado por desconhecidos, o OpenClaw ativa o **modo de pairing** por padrão.

*   **Primeiro contato**: quando você envia uma mensagem ao bot pela primeira vez em um canal novo (ex.: Telegram), ele retorna um código de pairing.
*   **Confirmação de autorização**: você precisa rodar `openclaw pairing approve <channel> <code>` na máquina host do OpenClaw para estabelecer a conexão.

![Secure Pairing](/pt-br/image/mod/openclaw.5_4.webp)

### 🤖 Conversas independentes vs. isolamento de chat em grupo

*   **Mensagens privadas (DMs)**: por padrão, elas compartilham a sessão `main` do Agent.
*   **Chats em grupo (Groups)**: cada grupo tem um ID de sessão independente para evitar confusão de contexto.
*   **Resposta a menção**: em chats em grupo, o OpenClaw normalmente precisa ser **mencionado com @** para responder, evitando spam.

## Perguntas frequentes

### Q1: Posso escolher apenas um software social?

Não, você pode configurar vários softwares sociais. O OpenClaw chama cada conexão com um software social diferente de canal.

### Q2: Por que meu bot não está me respondendo?

Diagnostique na seguinte ordem:

1.  **Rode `openclaw doctor`**: esta é a melhor ferramenta de autodiagnóstico e encontra a maioria dos erros de configuração.
2.  **Verifique a intent**: se for Discord, veja se o Message Content Intent está habilitado.
3.  **Verifique o pairing**: veja se o terminal está aguardando você digitar `pairing approve`.

### Q3: Posso usar sem configurar softwares sociais?

Sim, você pode enviar mensagens ao bot diretamente pelo backend do OpenClaw. No entanto, você precisa configurar uma senha e, se estiver em uma rede pública ou insegura, é melhor configurar o SSL. Consulte a Configuração 1 para detalhes.
