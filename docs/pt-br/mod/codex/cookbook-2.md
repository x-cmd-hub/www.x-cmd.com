---
url: /pt-br/mod/codex/cookbook-2.md
---

# `x codex ds` - Sem precisar de conta ChatGPT! Zero barreira para conectar o Codex ao modelo de IA DeepSeek

A série DeepSeek V4 agora dá suporte à OpenAI Responses API, então o Codex pode usar o DeepSeek direto como modelo de backend. Se você tiver problemas de acesso, latência ou custo com o modelo da OpenAI, trocar para o DeepSeek é uma opção mais estável e mais barata.

## Obter uma API Key do DeepSeek

::::ol
:::li Cadastre-se e entre na plataforma DeepSeek
Acesse a [plataforma DeepSeek](https://platform.deepseek.com/api_keys) para criar uma conta.
:::

:::li Crie uma API key
Gere uma nova key na página "API Keys". Vale a pena criar keys separadas para projetos diferentes, para facilitar o gerenciamento e o acompanhamento de uso.
:::
::::

## Iniciar o Codex com o DeepSeek

Com a key configurada, inicie o Codex pelo atalho do x-cmd.

::::ol
:::li Configurar o DeepSeek no x-cmd
```bash
x deepseek init
# Ou defina manualmente: x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li Iniciar o Codex
```bash
x codex ds
```
:::
::::

Você também pode iniciar direto por variável de ambiente:

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

O `x codex ds` usa por padrão o modelo `deepseek-v4-flash` e se conecta ao endpoint da DeepSeek Responses API em `https://api.deepseek.com`. O fluxo do agente e a interação pela CLI são praticamente idênticos aos do modelo ChatGPT nativo.

## Qual a diferença para o script de instalação oficial do DeepSeek?

O guia oficial de instalação do DeepSeek costuma pedir que você edite diretamente o `~/.codex/config.toml` e o `models.json`, gravando as entradas de modelo e provider do DeepSeek na configuração global. Funciona, mas tem alguns pontos negativos:

- **Ele altera a sua configuração existente**: se o `~/.codex/config.toml` já tiver `model`, `provider`, políticas de aprovação, MCP, hooks e afins customizados, editar o arquivo direto pode quebrar essas configurações.
- **Trocar de modelo é trabalhoso**: para voltar para a OpenAI, é preciso editar a configuração de novo.

O `x codex ds` segue outro caminho: usa o argumento `--config` do Codex para passar as settings do DeepSeek como **sobrescritas válidas só para a execução atual**:

- **Sem alterar a configuração global**: apenas o processo do Codex em execução é afetado; seu `config.toml` e `models.json` originais ficam intactos.
- **OpenAI e DeepSeek convivem**: rodar o `x codex` normalmente continua usando sua configuração da OpenAI, enquanto o `x codex ds` troca temporariamente para o DeepSeek.
