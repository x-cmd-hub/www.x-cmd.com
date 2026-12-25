---
url: /pt-pt/mod/claude/cookbook-6.md
---

# Tutorial do gateway de múltiplos modelos OpenRouter para o Claude Code - Guia de configuração do x claude openrouter

O [OpenRouter](https://openrouter.ai) é um gateway unificado de API de LLM que agrega centenas de modelos de fornecedores como Anthropic, OpenAI, Google, Meta e DeepSeek atrás de uma única interface compatível com a OpenAI. Este tutorial mostra o caminho completo da integração com o `x claude openrouter`.

## 🚀 Início rápido

O fluxo inteiro leva apenas três passos: obtém uma Key → inicializa a configuração → inicia o Claude Code.

::::ol
:::li Obter uma API Key do OpenRouter
Acede [openrouter.ai/keys](https://openrouter.ai/keys) para se registar e criar uma nova API Key. Recomendamos criar uma Key exclusiva para o Claude Code, para que tu possas gerir o uso e as cotas por finalidade depois.
:::

:::li Configurar o OpenRouter
Executa um único comando para entrar na configuração interativa:
```bash
x openrouter init
```
O sistema vai pedir que cole a API Key que acabou de obter, e tu também podes definir ali um modelo principal padrão e um modelo de subagente. Concluída a configuração, o x-cmd grava a Key, o endpoint e os modelos predefinidos de forma segura nas variáveis de ambiente, para que o `x claude openrouter` e os demais módulos relacionados ao OpenRouter os leiam.

![1](/pt-pt/image/mod/claude.4_1.webp)
:::

:::li Iniciar o Claude Code
Depois da inicialização, executa isto no teu terminal:
```bash
x claude openrouter
```
O x-cmd injeta automaticamente as seguintes variáveis de ambiente no processo do Claude Code:

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` — encaminha as requisições para o gateway do OpenRouter
- `ANTHROPIC_AUTH_TOKEN=<your OpenRouter Key>` — substitui a autenticação oficial
- `ANTHROPIC_MODEL` — o modelo principal padrão usado na inicialização
- `ANTHROPIC_SMALL_FAST_MODEL` — o modelo leve usado pelos subagentes

Depois de iniciado, tu conversas com o Claude Code exatamente como antes: leitura e escrita de ficheiros, pesquisa de código, comandos de terminal, Agent Skills e as demais capacidades não são afetadas pela troca de backend.
:::
::::

## 🧠 Trocar de modelo dentro do Claude Code

O verdadeiro valor do gateway OpenRouter é "um endpoint, muitos modelos". Depois de conectado, tu podes trocar o modelo subjacente sem reiniciar o Claude Code:

- **Especificar antes de iniciar**: durante o `x openrouter init`, escolhe um modelo principal e um modelo de subagente — por exemplo `anthropic/claude-sonnet-4.5`, `openai/gpt-5.4`, `google/gemini-2.5-pro`, `deepseek/deepseek-chat` etc.
- **Trocar na hora**: numa conversa do Claude Code, usa o comando `/model` para escolher o modelo da sessão atual — a troca tem efeito imediato.
- **Comparar a pedido**: no mesmo projeto, usa modelos diferentes para subtarefas diferentes (por exemplo, Claude para o desenho da arquitetura e um modelo Flash mais barato para completamentos e trabalhos leves).

O catálogo completo de modelos está disponível em [openrouter.ai/models](https://openrouter.ai/models), com filtros por preço, comprimento de contexto, suporte a tool calls e muito mais.

## ❓ Perguntas frequentes (FAQ)

### 💸 Q1: Quanto custa usar o OpenRouter?

O OpenRouter usa uma cobrança transparente baseada em tokens e costuma ser mais vantajoso do que chamar as APIs dos fornecedores diretamente. Tu acompanhas o uso e os custos em tempo real no console do OpenRouter.

### 🛠️ Q2: As funcionalidades originais do Claude Code serão afetadas?

Não. O `x claude openrouter` troca apenas o motor de inferência. As capacidades centrais do Claude Code — operações de ficheiro, pesquisa de código, execução no terminal e muito mais — são totalmente preservadas.

### 🚀 Q3: Qual modelo é o melhor para mim?

Isso depende das tuas necessidades específicas:
- Quer o suporte mais recente a stacks de tecnologia → **GPT-5**
- Prioriza a qualidade do código e a arquitetura → **Claude 4.5 Sonnet**
- Precisa de um bom suporte multilíngue → **Gemini Pro**
- Prefere o ecossistema open source → **Llama 3**

Recomendamos experimentar modelos diferentes em projetos reais para encontrar o parceiro de IA que melhor combina com o teu fluxo de trabalho.
