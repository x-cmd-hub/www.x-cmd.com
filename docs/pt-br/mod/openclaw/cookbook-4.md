---
url: /pt-br/mod/openclaw/cookbook-4.md
---

# 🚀 Início rápido: usando o OpenClaw no WhatsApp

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e seus recursos relacionados a agentes podem trazer riscos inerentes.<br>
Para evitar que os Agents saiam do controle ou continuem rodando inesperadamente, o X-CMD fornece uma ferramenta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta funciona como um "freio de emergência" capaz de fazer o seguinte:
- Encerramento forçado: mata imediatamente todos os processos do Agent relacionados;
- Preservação de dados: arquiva os dados de memória do Agent;
- Limpeza profunda: remove o diretório de execução original para eliminar o risco de recuperação automática.

Leitura relacionada: [[0201] Não rode o OpenClaw como root! X-CMD v0.7.15 lançado: encerre todos os Agents em execução com um único comando](https://x-cmd.com/blog/260201)
:::

Quer um assistente de IA sempre disponível no WhatsApp? Seja para ajudar você a escrever código, traduzir documentos ou só conversar, o **OpenClaw** (anteriormente Clawdbot) integra de forma transparente as capacidades dos grandes modelos ao seu celular por meio do protocolo WhatsApp Web.

Este tutorial vai te levar direto à prática, pulando a teoria tediosa.

## 🛠️ Passo um: instalar o clawdbot/openclaw

Para usar melhor o clawdbot/openclaw, criamos o módulo openclaw. Os usuários podem instalar e usar com um único comando:

```bash
x openclaw --install
```

Observe que este comando, além de instalar o openclaw, também instala as ferramentas de linha de comando comuns necessárias para rodar o openclaw, como as ferramentas de envio e recebimento etc. Além disso, se você estiver no macOS, ele também usa o brew para instalar as ferramentas específicas do macOS.

> Se você não tem o brew, pode rodar `x i brew` para instalar o brew rapidamente.

---

## Configure usando o assistente oficial

```bash
x openclaw onboard
```

### 1. Selecione o modo de configuração

Após iniciar, leia e aceite os termos e você verá duas opções:

*   **Quickstart**: opção recomendada. Guia você automaticamente pela configuração principal, que pode ser modificada depois via `x openclaw configure`.
*   **Manual**: adequado para usuários avançados que quiserem personalizar os detalhes.

Aqui escolhemos **Quickstart**.

### 2. Escolha seu modelo de IA

Com base no status da sua conta de API, selecione o provider correspondente (OpenAI, Gemini, Claude, Kimi etc.) e a versão específica do modelo.

![Configure Model](/pt-br/image/mod/openclaw.2_1.webp)

### 3. Conecte o WhatsApp (escaneie o QR code para entrar)

Depois de selecionar o WhatsApp nesta etapa, o terminal vai exibir um QR code. Abra o WhatsApp no seu celular -> **Configurações** -> **Aparelhos conectados** -> **Conectar aparelho**, e escaneie o QR code no terminal.
Depois de escanear com sucesso, o terminal vai mostrar `WhatsApp logged in`.

![Configure Model](/pt-br/image/mod/openclaw.5_2.webp)

### 4. Configure as skills e os hooks

Durante o processo, o sistema vai perguntar se você quer configurar as "skills" predefinidas.

*   **Instalação de skills**: você pode confirmar a instalação diretamente. O assistente costuma perguntar qual gerenciador de pacotes você quer usar; se você tiver o Node.js instalado, escolha **npm**.
*   **Selecione os recursos**: você pode escolher as skills de sua preferência com base nas descrições, ou pulá-las (você sempre pode instalá-las depois em uma conversa).

![Configure Skills](/pt-br/image/mod/openclaw.2_2.webp)

Por fim, o assistente vai perguntar se você quer habilitar os três plugins importantes a seguir; recomenda-se habilitar todos:

*   **`boot-md` (Boot Guide)**: carrega automaticamente um texto Markdown toda vez que o bot inicia. Você pode escrever regras, preferências ou o contexto do projeto aqui.
*   **`command-logger` (Command Log)**: registra as operações importantes que você faz no terminal. É muito útil para diagnosticar e revisar depois.
*   **`session-memory` (Session Memory)**: salva o estado das conversas, permitindo que o bot "lembre" o contexto anterior depois de reiniciar.

## Iniciar o gateway

Após a configuração, execute o comando abaixo para iniciar o serviço:

```bash
x openclaw gateway
```

![Start Gateway](/pt-br/image/mod/openclaw.2_3.webp)

Se o seu sistema for Linux e o systemd não estiver instalado, você pode executar o comando abaixo para iniciar o serviço:

```bash
x openclaw start
```

Uma vez iniciado, você pode conversar com seu assistente de IA no WhatsApp.

![Connect test](/pt-br/image/mod/openclaw.4_1.webp)

---

## ❓ Perguntas frequentes (FAQ)

| Pergunta | Solução |
| :------- | :------- |
| **O QR code aparece com caracteres embaralhados?** | Tente aumentar a janela do terminal, ou troque para um terminal compatível com UTF-8 (ex.: iTerm2, VS Code Terminal). |
| **Desconexões frequentes?** | Certifique-se de que o dispositivo que roda o OpenClaw não entre em modo de suspensão e tenha uma conexão de rede estável. |
| **O bot não responde?** | Verifique os logs do `x openclaw serve`. Se for um chat em grupo, por padrão você precisa **mencionar o bot com @** para disparar uma resposta. |
