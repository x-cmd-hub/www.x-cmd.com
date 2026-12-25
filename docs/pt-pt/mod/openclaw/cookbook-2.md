---
url: /pt-pt/mod/openclaw/cookbook-2.md
---

# Configuração 1: começa a conectar a um modelo de linguagem grande e usando a página de gestão rapidamente

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e os seus recursos relacionados a agentes podem trazer riscos inerentes.<br>
Para evitar que os Agents saiam do controlo ou continuem a correr inesperadamente, o X-CMD fornece uma ferramenta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta funciona como um "freio de emergência" capaz de fazer o seguinte:
- Encerramento forçado: mata imediatamente todos os processos do Agent relacionados;
- Preservação de dados: arquiva os dados de memória do Agent;
- Limpeza profunda: remove o diretório de execução original para eliminar o risco de recuperação automática.

Leitura relacionada: [[0201] Não executa o OpenClaw como root! X-CMD v0.7.15 lançado: encerra todos os Agents em execução com um único comando](https://x-cmd.com/blog/260201)
:::

A configuração não é difícil, só exige um pouco de paciência ~ Para deixar todo o processo mais sistemático e fácil de entender, dividimos a configuração em duas secções principais:

1. Para conectar ao cérebro de IA, tu precisas configurar a autenticação de acesso aos modelos de linguagem grandes.
2. Para receber informações de software sociais, tu precisas configurar a autenticação de login nesses softwares sociais.

Nosso tutorial vai ajudar-te primeiro a concluir o passo 1, porque, assim que ele estiver pronto, tu já consegues enviar mensagens de teste rapidamente no terminal ou na interface web, atingindo o primeiro marco, e só então integrar os softwares sociais.

Observa que o segundo passo, um pouco mais complexo, não é estritamente necessário -- se tu tens um servidor e usas a página de gestão diretamente para enviar mensagens.
<!--

## Configurar as API KEY do openai, claude, gemini

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

## Usa o assistente oficial para configurar

```bash
x openclaw onboard
```

### 1. Seleciona o modo de configuração

Após iniciar, lê e aceite os termos e tu verás duas opções:

*   **Quickstart**: opção recomendada. Guia tu automaticamente pela configuração principal, que pode ser modificada depois via `x openclaw configure`.
*   **Manual**: adequado para utilizadores avançados que quiserem personalizar itens específicos.

Aqui escolhemos **Quickstart**.

### 2. Escolhe o teu modelo de IA

Com base no status da tua conta de API, seleciona o provider correspondente (OpenAI, Gemini, Claude, Kimi etc.) e o tipo de modelo específico.

![Configura Model](/pt-pt/image/mod/openclaw.2_1.webp)

### 3. Salta a configuração de software sociais (opcional)

O assistente vai perguntar se tu queres configurar software sociais. Para colocar o processo funcionando rapidamente, podemos **saltar** esta etapa por enquanto e priorizar deixar a interface web funcionando.

![Social Software Configuration](/pt-pt/image/mod/openclaw.6_5.webp)

### 4. Configura as skills e os hooks

Durante o processo, o sistema vai perguntar se tu queres configurar as "skills" predefinidas.

*   **Instalação de skills**: tu podes confirmar a instalação diretamente. O assistente costuma perguntar qual gestor de pacotes tu queres usar; se tu tiveres o Node.js instalado, escolhe **npm**.
*   **Seleciona os recursos**: tu podes escolher as skills da tua preferência com base nas descrições, ou pulá-las diretamente (tu sempre podes instalá-las depois numa conversa).

![Configura Skills](/pt-pt/image/mod/openclaw.2_2.webp)

Por fim, o assistente vai perguntar se tu queres ativar os três plugins importantes a seguir. Recomenda-se ativar todos:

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

Agora, o teu primeiro marco foi alcançado! Abre o navegador e acesse: http://127.0.0.1:18789/chat. tu já podes começar a trabalhar com o teu assistente de IA na página web.

## Proteja o teu servidor com SSL

Se tu estás num servidor dedicado e tens um domínio, pode usar o certbot para assinar um certificado SSL e proteger o teu servidor.

```bash
# Instalar o certbot
x env use certbot
certbot
```
