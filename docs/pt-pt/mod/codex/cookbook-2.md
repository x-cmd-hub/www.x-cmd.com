---
url: /pt-pt/mod/codex/cookbook-2.md
---

# `x codex ds` - Sem precisar de conta ChatGPT! Zero barreira para conectar o Codex ao modelo de IA DeepSeek

A série DeepSeek V4 agora dá suporte à OpenAI Responses API, então o Codex pode usar o DeepSeek direto como modelo de backend. Se tu tiveres problemas de acesso, latência ou custo com o modelo da OpenAI, trocar para o DeepSeek é uma opção mais estável e mais barata.

## Obter uma API Key do DeepSeek

::::ol
:::li Regista-te e inicia sessão na plataforma DeepSeek
Acede a [plataforma DeepSeek](https://platform.deepseek.com/api_keys) para criar uma conta.
:::

:::li Cria uma API key
Gera uma nova key na página "API Keys". Vale a pena criar keys separadas para projetos diferentes, para facilitar a gestão e o acompanhamento de uso.
:::
::::

## Iniciar o Codex com o DeepSeek

Com a key configurada, inicia o Codex pelo atalho do x-cmd.

::::ol
:::li Configurar o DeepSeek no x-cmd
```bash
x deepseek init
# Ou define manualmente: x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li Iniciar o Codex
```bash
x codex ds
```
:::
::::

Tu também podes iniciar direto por variável de ambiente:

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

O `x codex ds` usa por defeito o modelo `deepseek-v4-flash` e conecta-se ao endpoint da DeepSeek Responses API em `https://api.deepseek.com`. O fluxo do agente e a interação pela CLI são praticamente idênticos aos do modelo ChatGPT nativo.

## Qual a diferença para o script de instalação oficial do DeepSeek?

O guia oficial de instalação do DeepSeek costuma pedir que tu edites diretamente o `~/.codex/config.toml` e o `models.json`, gravando as entradas de modelo e provider do DeepSeek na configuração global. Funciona, mas tem alguns pontos negativos:

- **Ele altera a tua configuração existente**: se o `~/.codex/config.toml` já tiver `model`, `provider`, políticas de aprovação, MCP, hooks e afins personalizados, editar o ficheiro direto pode quebrar essas configurações.
- **Trocar de modelo é trabalhoso**: para voltar para a OpenAI, é preciso editar a configuração de novo.

O `x codex ds` segue outro caminho: usa o argumento `--config` do Codex para passar as settings do DeepSeek como **sobrescritas válidas só para a execução atual**:

- **Sem alterar a configuração global**: apenas o processo do Codex em execução é afetado; o teu `config.toml` e `models.json` originais ficam intactos.
- **OpenAI e DeepSeek convivem**: executar o `x codex` normalmente continua a usar a tua configuração da OpenAI, enquanto o `x codex ds` troca temporariamente para o DeepSeek.
