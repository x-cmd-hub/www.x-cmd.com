---
url: /pt-pt/mod/openclaw/cookbook-4.md
---

# 🚀 Início rápido: usar o OpenClaw no WhatsApp

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e os seus recursos relacionados a agentes podem trazer riscos inerentes.<br>
Para evitar que os Agents saiam do controlo ou continuem a correr inesperadamente, o X-CMD fornece uma ferramenta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta funciona como um "freio de emergência" capaz de fazer o seguinte:
- Encerramento forçado: mata imediatamente todos os processos do Agent relacionados;
- Preservação de dados: arquiva os dados de memória do Agent;
- Limpeza profunda: remove o diretório de execução original para eliminar o risco de recuperação automática.

Leitura relacionada: [[0201] Não executa o OpenClaw como root! X-CMD v0.7.15 lançado: encerra todos os Agents em execução com um único comando](https://x-cmd.com/blog/260201)
:::

Queres um assistente de IA sempre disponível no WhatsApp? Seja para ajudar-te a escrever código, traduzir documentos ou só conversar, o **OpenClaw** (anteriormente Clawdbot) integra de forma transparente as capacidades dos grandes modelos ao teu telemóvel por meio do protocolo WhatsApp Web.

Este tutorial vai levar-te direto à prática, pulando a teoria tediosa.

## 🛠️ Passo um: instalar o clawdbot/openclaw

Para usar melhor o clawdbot/openclaw, criamos o módulo openclaw. Os utilizadores podem instalar e usar com um único comando:

```bash
x openclaw --install
```

Observa que este comando, além de instalar o openclaw, também instala as ferramentas de linha de comandos comuns necessárias para executar o openclaw, como as ferramentas de envio e recebimento etc. Além disso, se tu estiveres no macOS, ele também usa o brew para instalar as ferramentas específicas do macOS.

> Se tu não tens o brew, pode executar `x i brew` para instalar o brew rapidamente.

---

## Configura usando o assistente oficial

```bash
x openclaw onboard
```

### 1. Seleciona o modo de configuração

Após iniciar, lê e aceite os termos e tu verás duas opções:

*   **Quickstart**: opção recomendada. Guia tu automaticamente pela configuração principal, que pode ser modificada depois via `x openclaw configure`.
*   **Manual**: adequado para utilizadores avançados que quiserem personalizar os detalhes.

Aqui escolhemos **Quickstart**.

### 2. Escolhe o teu modelo de IA

Com base no status da tua conta de API, seleciona o provider correspondente (OpenAI, Gemini, Claude, Kimi etc.) e a versão específica do modelo.

![Configura Model](/pt-pt/image/mod/openclaw.2_1.webp)

### 3. Conecta o WhatsApp (lê o QR code para entrar)

Depois de selecionar o WhatsApp nesta etapa, o terminal vai exibir um QR code. Abre o WhatsApp no teu telemóvel -> **Configurações** -> **Aparelhos conectados** -> **Conectar aparelho**, e lê o QR code no terminal.
Depois de analisar com sucesso, o terminal vai mostrar `WhatsApp logged in`.

![Configura Model](/pt-pt/image/mod/openclaw.5_2.webp)

### 4. Configura as skills e os hooks

Durante o processo, o sistema vai perguntar se tu queres configurar as "skills" predefinidas.

*   **Instalação de skills**: tu podes confirmar a instalação diretamente. O assistente costuma perguntar qual gestor de pacotes tu queres usar; se tu tiveres o Node.js instalado, escolhe **npm**.
*   **Seleciona os recursos**: tu podes escolher as skills da tua preferência com base nas descrições, ou pulá-las (tu sempre podes instalá-las depois numa conversa).

![Configura Skills](/pt-pt/image/mod/openclaw.2_2.webp)

Por fim, o assistente vai perguntar se tu queres ativar os três plugins importantes a seguir; recomenda-se ativar todos:

*   **`boot-md` (Boot Guide)**: carrega automaticamente um texto Markdown toda vez que o bot inicia. Tu podes escrever regras, preferências ou o contexto do projeto aqui.
*   **`command-logger` (Command Log)**: regista as operações importantes que tu fazes no terminal. É muito útil para diagnosticar e revisar depois.
*   **`session-memory` (Session Memory)**: guarda o estado das conversas, permitindo que o bot "lembre" o contexto anterior depois de reiniciar.

## Iniciar o gateway

Após a configuração, executa o comando abaixo para iniciar o serviço:

```bash
x openclaw gateway
```

![Start Gateway](/pt-pt/image/mod/openclaw.2_3.webp)

Se o teu sistema for Linux e o systemd não estiver instalado, tu podes executar o comando abaixo para iniciar o serviço:

```bash
x openclaw start
```

Uma vez iniciado, tu podes conversar com o teu assistente de IA no WhatsApp.

![Connect test](/pt-pt/image/mod/openclaw.4_1.webp)

---

## ❓ Perguntas frequentes (FAQ)

| Pergunta | Solução |
| :------- | :------- |
| **O QR code aparece com caracteres embaralhados?** | Tenta aumentar a janela do terminal, ou troca para um terminal compatível com UTF-8 (ex.: iTerm2, VS Code Terminal). |
| **Desconexões frequentes?** | Certifica-te de que o dispositivo que executa o OpenClaw não entre em modo de suspensão e tenha uma ligação de rede estável. |
| **O bot não responde?** | Verifica os logs do `x openclaw serve`. Se for um chat em grupo, por defeito tu precisas **mencionar o bot com @** para disparar uma resposta. |
