---
url: /pt-pt/mod/openclaw/cookbook-6.md
---

# Configurar o bot do Feishu

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e os seus recursos relacionados a agentes podem trazer riscos inerentes.<br>
Para evitar que os Agents saiam do controlo ou continuem a correr inesperadamente, o X-CMD fornece uma ferramenta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta funciona como um "freio de emergência" capaz de fazer o seguinte:
- Encerramento forçado: mata imediatamente todos os processos do Agent relacionados;
- Preservação de dados: arquiva os dados de memória do Agent;
- Limpeza profunda: remove o diretório de execução original para eliminar o risco de recuperação automática.

Leitura relacionada: [[0201] Não executa o OpenClaw como root! X-CMD v0.7.15 lançado: encerra todos os Agents em execução com um único comando](https://x-cmd.com/blog/260201)
:::

Este tutorial vai guiar-te na criação de um ambiente OpenClaw do zero, integrando o plugin `@m1heng-clawd/feishu` para conectar o Feishu ao OpenClaw, o que permite que tu controlos o OpenClaw diretamente pelo Feishu.

## (Passo um) Criar um bot do Feishu

1. Acede ao console de desenvolvedor do Feishu

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. Cria e publica uma aplicação de bot

![Criar uma aplicação de bot](/pt-pt/image/mod/openclaw.6_1.webp)

3. Consulta a aplicação para obter o AppID e o App Secret

![Obter AppID e App Secret](/pt-pt/image/mod/openclaw.6_2.webp)

4. Regista o AppID e o App Secret para usar mais tarde

![Registar AppID e App Secret](/pt-pt/image/mod/openclaw.6_3.webp)

## (Passo dois) Instalar e configurar o OpenClaw

```bash
x openclaw --install
```

Entra na configuração interativa de inicialização do OpenClaw

```bash
openclaw onboard
```

Define apenas o modelo de IA a ser usado

![Configuração inicial](/pt-pt/image/mod/openclaw.6_4.webp)

Seleciona "Skip for now" para o canal de chat

![Selecionar o canal de bate-papo](/pt-pt/image/mod/openclaw.6_5.webp)

Adiciona as outras configurações que forem necessárias

Depois de concluir a configuração de inicialização, acede à interface de Chat na web e envia uma mensagem para testar se o modelo de IA está a funcionar corretamente.

![Configuração inicial concluída, entre na Web UI](/pt-pt/image/mod/openclaw.6_6.webp)

PS: se a UI de seleção acima não aparecer, significa que o serviço não conseguiu iniciar. Tu podes executar o comando abaixo para iniciar o serviço manualmente e ver os logs:

```bash
openclaw gateway --port 18789 --verbose
```

Envia uma mensagem no terminal ou na web para testar se o modelo de IA configurado está a funcionar corretamente.

![Enviar uma mensagem para testar se o modelo de IA está a funcionar corretamente](/pt-pt/image/mod/openclaw.6_7.webp)

## (Passo três) Instalar o plugin `@m1heng-clawd/feishu` e adicionar o canal do Feishu

```bash
openclaw plugins install @m1heng-clawd/feishu
```

Configura o AppID e o App Secret obtidos

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![Configurar os parâmetros do bot do Feishu](/pt-pt/image/mod/openclaw.6_8.webp)

Reinicia para aplicar as mudanças

```bash
openclaw gateway restart
```

Encontra a aplicação de bot no Feishu e inicia um chat

![Encontre a aplicação de bot no Feishu e inicia um chat](/pt-pt/image/mod/openclaw.6_9.webp)

![Iniciar um bate-papo](/pt-pt/image/mod/openclaw.6_10.webp)

Por fim, aqui estão alguns comandos mais usados:

```bash
openclaw gateway                 # Iniciar o serviço
openclaw gateway stop            # Parar o serviço
openclaw gateway restart         # Reiniciar o serviço
```
