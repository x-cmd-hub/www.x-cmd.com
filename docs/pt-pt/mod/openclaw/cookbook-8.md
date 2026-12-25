---
url: /pt-pt/mod/openclaw/cookbook-8.md
---

# Configurar o robô do WxWork

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e os recursos relacionados a agentes podem trazer certos riscos.<br>Para evitar que os agentes saiam do controlo ou fiquem executando continuamente, o X-CMD fornece uma ferramenta de "último recurso" chamada [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta funciona como um "freio de emergência" que pode:
- Interromper o circuito à força: encerrar imediatamente todos os processos do agente relacionados;
- Preservação de dados: arquivar os dados de memória do agente;
- Limpeza completa: remover o diretório de execução original para eliminar qualquer risco de recuperação automática.

Leitura relacionada: [[0201] NÃO usa clawdbot openclaw como root! x-cmd 0.7.15, um comando para encerrar todos os Agents em execução](https://x-cmd.com/blog/260201)
:::

Este tutorial vai acompanhar-te na instalação do OpenClaw do zero, usando o plugin `@wecom/wecom-openclaw-plugin` para conectar o WxWork ao OpenClaw, o que permite comandar o OpenClaw diretamente pelo WxWork.

## (Passo 1) Criar um robô inteligente do WxWork

1. No cliente do WxWork, clica em "Workbench" - "Smart Robot", depois em "Create Robot" - "Manual Creation", e seleciona o modo API para criar

![Criar robô](/pt-pt/image/mod/openclaw.8_1.webp)
![Selecionar o modo API para criar](/pt-pt/image/mod/openclaw.8_2.webp)

2. Escolhe criar usando o modo "Long Connection", obtém o **Bot ID** e o **Secret**, e guarda-os para usar depois

![Selecionar Long Connection e obter credenciais](/pt-pt/image/mod/openclaw.8_3.webp)

## (Passo 2) Instalar e configurar o OpenClaw

A maioria das pessoas já instalou e configurou o OpenClaw, então não vamos cobrir isso aqui. Se tu ainda não instalaste nem configurou, clica no link abaixo para ver as instruções:

- [Configuração inicial](/pt-pt/mod/openclaw/cookbook-2.md)

## (Passo 3) Adicionar o canal do WxWork

Configura o Bot ID e o Secret que tu obteves

```bash
x qywx init
```

![Configurar robô](/pt-pt/image/mod/openclaw.8_4.webp)


Conecta ao WxWork

```bash
x openclaw --setup qywx
```

![Conectando ao WxWork](/pt-pt/image/mod/openclaw.8_5.webp)


Envia uma mensagem ao teu robô e tu receberás uma chave de configuração. Depois pareie o robô com o comando abaixo:

```bash
x openclaw pairing approve wecom <pairing code>
```

![Confirmação de pareamento bem-sucedido](/pt-pt/image/mod/openclaw.8_6.webp)

Depois do pareamento bem-sucedido, tu podes conversar com o teu lagosta

![Conversando com o Lobster](/pt-pt/image/mod/openclaw.8_7.webp)
