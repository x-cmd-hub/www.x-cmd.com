---
url: /pt-br/mod/openclaw/cookbook-5.md
---

# Configurar o bot do Telegram

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e seus recursos relacionados a agentes podem trazer riscos inerentes.<br>
Para evitar que os Agents saiam do controle ou continuem rodando inesperadamente, o X-CMD fornece uma ferramenta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta funciona como um "freio de emergência" capaz de fazer o seguinte:
- Encerramento forçado: mata imediatamente todos os processos do Agent relacionados;
- Preservação de dados: arquiva os dados de memória do Agent;
- Limpeza profunda: remove o diretório de execução original para eliminar o risco de recuperação automática.

Leitura relacionada: [[0201] Não rode o OpenClaw como root! X-CMD v0.7.15 lançado: encerre todos os Agents em execução com um único comando](https://x-cmd.com/blog/260201)
:::

Este tutorial vai te guiar na criação de um ambiente openclaw do zero e na vinculação de um bot do Telegram como ponto de entrada do chat.

## (Passo um) Criar um bot do Telegram

1. Adicione o canal [BotFather](https://t.me/botfather)

2. Envie o comando /newbot e siga as instruções para definir o nome e o username do bot (deve terminar com "bot").
- Depois de criar com sucesso, o BotFather fornecerá um API Token. Copie e guarde-o.

![BotFather](/pt-br/image/mod/openclaw.5_1.webp)

## (Passo dois) Instalar e configurar o openclaw

```bash
x openclaw --install
```

Entre na configuração interativa de inicialização do openclaw

```bash
x openclaw onboard
```

Defina apenas o modelo de IA a ser usado

![Configuração inicial](/pt-br/image/mod/openclaw.6_4.webp)

Selecione "Telegram" como canal de chat e informe o token do bot do Telegram.

![Selecionar o canal de bate-papo do Telegram](/pt-br/image/mod/openclaw.5_2.webp)

Adicione as outras configurações que forem necessárias.

Depois de concluir a configuração de inicialização, acesse a interface de Chat na web e envie uma mensagem para testar se o modelo de IA está funcionando corretamente.

![Configuração inicial concluída, entre na Web UI](/pt-br/image/mod/openclaw.6_6.webp)

PS: se a seleção de UI acima não aparecer, significa que o serviço não conseguiu iniciar. Você pode executar os comandos abaixo para iniciar o serviço manualmente e exibir os logs.

```bash
# Se não iniciar normalmente, rode o comando abaixo
x openclaw gateway --port 18789 --verbose # Fechar o terminal também vai parar o serviço

# Iniciar o serviço em segundo plano
x openclaw gateway --port 18789 --verbose & # Fechar o terminal vai manter o serviço rodando
```

Envie uma mensagem no terminal ou na web para testar se o modelo de IA configurado está funcionando corretamente.

![Enviar uma mensagem para testar se o modelo de IA está funcionando corretamente](/pt-br/image/mod/openclaw.6_7.webp)

## Vincule o bot do Telegram ao openclaw

- Por padrão, o bot do openclaw não é um bot público. Ele precisa ser pareado por mensagens antes de poder ser usado normalmente.
1. Envie /start no chat do bot do Telegram. O bot vai retornar um código de pairing. Rode o comando abaixo conforme a instrução.
```bash
openclaw pairing approve telegram <code>
```
![Código de pareamento do Telegram](/pt-br/image/mod/openclaw.5_3.webp)

![Resultado do pareamento do openclaw](/pt-br/image/mod/openclaw.5_4.webp)

2. Todos os passos estão concluídos. Você já pode conversar tranquilamente com o bot de IA.

![Começar a conversar](/pt-br/image/mod/openclaw.5_5.webp)


Por fim, aqui estão alguns comandos mais usados:

```bash
openclaw gateway                 # Iniciar o serviço
openclaw gateway stop            # Parar o servicio
openclaw gateway restart         # Reiniciar o serviço
```
