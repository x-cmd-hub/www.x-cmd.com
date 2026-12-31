---
url: /pt-br/mod/openclaw/cookbook-6.md
---

# Configurar o bot do Feishu

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e seus recursos relacionados a agentes podem trazer riscos inerentes.<br>
Para evitar que os Agents saiam do controle ou continuem rodando inesperadamente, o X-CMD fornece uma ferramenta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta funciona como um "freio de emergência" capaz de fazer o seguinte:
- Encerramento forçado: mata imediatamente todos os processos do Agent relacionados;
- Preservação de dados: arquiva os dados de memória do Agent;
- Limpeza profunda: remove o diretório de execução original para eliminar o risco de recuperação automática.

Leitura relacionada: [[0201] Não rode o OpenClaw como root! X-CMD v0.7.15 lançado: encerre todos os Agents em execução com um único comando](https://x-cmd.com/blog/260201)
:::

Este tutorial vai te guiar na criação de um ambiente OpenClaw do zero, integrando o plugin `@m1heng-clawd/feishu` para conectar o Feishu ao OpenClaw, o que permite que você controle o OpenClaw diretamente pelo Feishu.

## (Passo um) Criar um bot do Feishu

1. Acesse o console de desenvolvedor do Feishu

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. Crie e publique um aplicativo de bot

![Criar um aplicativo de bot](/pt-br/image/mod/openclaw.6_1.webp)

3. Consulte o aplicativo para obter o AppID e o App Secret

![Obter AppID e App Secret](/pt-br/image/mod/openclaw.6_2.webp)

4. Registre o AppID e o App Secret para usar mais tarde

![Registrar AppID e App Secret](/pt-br/image/mod/openclaw.6_3.webp)

## (Passo dois) Instalar e configurar o OpenClaw

```bash
x openclaw --install
```

Entre na configuração interativa de inicialização do OpenClaw

```bash
openclaw onboard
```

Defina apenas o modelo de IA a ser usado

![Configuração inicial](/pt-br/image/mod/openclaw.6_4.webp)

Selecione "Skip for now" para o canal de chat

![Selecionar o canal de bate-papo](/pt-br/image/mod/openclaw.6_5.webp)

Adicione as outras configurações que forem necessárias

Depois de concluir a configuração de inicialização, acesse a interface de Chat na web e envie uma mensagem para testar se o modelo de IA está funcionando corretamente.

![Configuração inicial concluída, entre na Web UI](/pt-br/image/mod/openclaw.6_6.webp)

PS: se a UI de seleção acima não aparecer, significa que o serviço não conseguiu iniciar. Você pode executar o comando abaixo para iniciar o serviço manualmente e ver os logs:

```bash
openclaw gateway --port 18789 --verbose
```

Envie uma mensagem no terminal ou na web para testar se o modelo de IA configurado está funcionando corretamente.

![Enviar uma mensagem para testar se o modelo de IA está funcionando corretamente](/pt-br/image/mod/openclaw.6_7.webp)

## (Passo três) Instalar o plugin `@m1heng-clawd/feishu` e adicionar o canal do Feishu

```bash
openclaw plugins install @m1heng-clawd/feishu
```

Configure o AppID e o App Secret obtidos

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![Configurar os parâmetros do bot do Feishu](/pt-br/image/mod/openclaw.6_8.webp)

Reinicie para aplicar as mudanças

```bash
openclaw gateway restart
```

Encontre o aplicativo de bot no Feishu e inicie um chat

![Encontre o aplicativo de bot no Feishu e inicie um chat](/pt-br/image/mod/openclaw.6_9.webp)

![Iniciar um bate-papo](/pt-br/image/mod/openclaw.6_10.webp)

Por fim, aqui estão alguns comandos mais usados:

```bash
openclaw gateway                 # Iniciar o serviço
openclaw gateway stop            # Parar o serviço
openclaw gateway restart         # Reiniciar o serviço
```
