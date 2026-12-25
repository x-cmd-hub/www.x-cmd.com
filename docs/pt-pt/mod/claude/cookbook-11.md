---
url: /pt-pt/mod/claude/cookbook-11.md
---

# Tutorial: como trocar o Claude Code para o modelo Gemini 3.0 - guia de configuração do x claude router

::: warning Aviso importante
**O claude-code-router não funciona mais.** O Claude Code mudou a lógica interna de autenticação na versão 2.x, mas o claude-code-router não foi adaptado. A última atualização de código do projeto foi em 2026-01-06 e ele parece ter sido descontinuado.

Vê a [issue do claude-code-router no GitHub](https://github.com/musistudio/claude-code-router/issues) para mais detalhes.
:::

**`x claude router`** integra o [claude-code-router](https://github.com/musistudio/claude-code-router), permitindo que o Claude Code deixa de ficar limitado aos modelos da Anthropic e se conecte ao Gemini 3.0.

## Etapa 1: obter a API Key do Gemini

Para experimentar o Gemini 3.0, tu primeiro precisas de uma key:

1.  Acede a [Google AI Studio Platform](https://aistudio.google.com/app/api-keys) e entre com a tua conta do Google.
2.  Clica em **"Get API key"** para criar uma key.
    *   *O Google oferece um nível gratuito para a série Gemini, suficiente para a maioria das necessidades de programação de desenvolvedores individuais.*
    *   *Atualmente, não há nível gratuito para o gemini-3-pro-preview na API do Gemini. Tu precisas migrar a tua conta do Google para uma conta paga para continuar experimentar o Gemini 3.0.*

## Etapa 2: configurar a estratégia de encaminhamento

Depois de obter a API Key, segue estes passos para concluir a configuração.

```bash
# 1. Configurar a API key do Gemini
x gemini init
# tu também podes configurar a API Key do Gemini pelo x-cmd -> x gemini --cfg apikey="<your_api>"

# 2. Configurar o claude code para usar o modelo Gemini 3.0
x claude router setup --gemini gemini-3-pro-preview
```

## Etapa 3: iniciar o Claude Code!

Tudo pronto, agora é hora de ver as capacidades "mais fortes da Terra".

```bash
# Vamos lá! Deixa o Gemini 3.0 assumir o comando do teu Claude Code
x claude router code
```
