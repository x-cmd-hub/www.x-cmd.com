---
url: /pt-br/mod/openclaw/cookbook-2.md
---

# Configuração 1: comece conectando a um modelo de linguagem grande e usando a página de gerenciamento rapidamente

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e seus recursos relacionados a agentes podem trazer riscos inerentes.<br>
Para evitar que os Agents saiam do controle ou continuem rodando inesperadamente, o X-CMD fornece uma ferramenta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta funciona como um "freio de emergência" capaz de fazer o seguinte:
- Encerramento forçado: mata imediatamente todos os processos do Agent relacionados;
- Preservação de dados: arquiva os dados de memória do Agent;
- Limpeza profunda: remove o diretório de execução original para eliminar o risco de recuperação automática.

Leitura relacionada: [[0201] Não rode o OpenClaw como root! X-CMD v0.7.15 lançado: encerre todos os Agents em execução com um único comando](https://x-cmd.com/blog/260201)
:::

A configuração não é difícil, só exige um pouco de paciência ~ Para deixar todo o processo mais sistemático e fácil de entender, dividimos a configuração em duas seções principais:

1. Para conectar ao cérebro de IA, você precisa configurar a autenticação de acesso aos modelos de linguagem grandes.
2. Para receber informações de softwares sociais, você precisa configurar a autenticação de login nesses softwares sociais.

Nosso tutorial vai ajudar você primeiro a concluir o passo 1, porque, assim que ele estiver pronto, você já consegue enviar mensagens de teste rapidamente no terminal ou na interface web, atingindo o primeiro marco, e só então integrar os softwares sociais.

Observe que o segundo passo, um pouco mais complexo, não é estritamente necessário -- se você tem um servidor e usa a página de gerenciamento diretamente para enviar mensagens.
<!--

## Configurar as API KEY do openai, claude, gemini

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

## Use o assistente oficial para configurar

```bash
x openclaw onboard
```

### 1. Selecione o modo de configuração

Após iniciar, leia e aceite os termos e você verá duas opções:

*   **Quickstart**: opção recomendada. Guia você automaticamente pela configuração principal, que pode ser modificada depois via `x openclaw configure`.
*   **Manual**: adequado para usuários avançados que quiserem personalizar itens específicos.

Aqui escolhemos **Quickstart**.

### 2. Escolha seu modelo de IA

Com base no status da sua conta de API, selecione o provider correspondente (OpenAI, Gemini, Claude, Kimi etc.) e o tipo de modelo específico.

![Configure Model](/pt-br/image/mod/openclaw.2_1.webp)

### 3. Pule a configuração de softwares sociais (opcional)

O assistente vai perguntar se você quer configurar softwares sociais. Para colocar o processo funcionando rapidamente, podemos **pular** esta etapa por enquanto e priorizar deixar a interface web funcionando.

![Social Software Configuration](/pt-br/image/mod/openclaw.6_5.webp)

### 4. Configure as skills e os hooks

Durante o processo, o sistema vai perguntar se você quer configurar as "skills" predefinidas.

*   **Instalação de skills**: você pode confirmar a instalação diretamente. O assistente costuma perguntar qual gerenciador de pacotes você quer usar; se você tiver o Node.js instalado, escolha **npm**.
*   **Selecione os recursos**: você pode escolher as skills de sua preferência com base nas descrições, ou pulá-las diretamente (você sempre pode instalá-las depois em uma conversa).

![Configure Skills](/pt-br/image/mod/openclaw.2_2.webp)

Por fim, o assistente vai perguntar se você quer habilitar os três plugins importantes a seguir. Recomenda-se habilitar todos:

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

Agora, seu primeiro marco foi alcançado! Abra o navegador e acesse: http://127.0.0.1:18789/chat. Você já pode começar a trabalhar com seu assistente de IA na página web.

## Proteja seu servidor com SSL

Se você está em um servidor dedicado e tem um domínio, pode usar o certbot para assinar um certificado SSL e proteger seu servidor.

```bash
# Instalar o certbot
x env use certbot
certbot
```
