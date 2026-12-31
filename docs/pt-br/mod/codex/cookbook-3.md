---
url: /pt-br/mod/codex/cookbook-3.md
---

# Como o `x codex` integra modelos de terceiros

Por padrão, o Codex usa a família de modelos ChatGPT da OpenAI. Para quem está no chines continental, acessar o ChatGPT pode esbarrar em restrições de rede ou de conta. O módulo `x codex` oferece subcomandos como `zhipu` e `minimax`, que permitem trocar o Codex por modelos chineses de terceiros como a Zhipu AI e a MiniMax — sem VPN e sem conta no exterior, com respostas mais rápidas e acesso mais estável.

Abaixo está o método de integração de cada provider.

## Integrando a Zhipu AI

A Zhipu AI é um dos principais providers de grandes modelos da China. A família de modelos GLM (como o GLM-5.3) se sai bem na geração de código, em perguntas e respostas de conhecimento e em tarefas afins.

### Obter uma API Key da Zhipu

::::ol
:::li Cadastre-se e entre na Plataforma Aberta da Zhipu AI
Acesse a [Plataforma Aberta da Zhipu AI](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) para criar uma conta.
:::

:::li Crie uma API Key
Gere uma nova key na página "API Keys". Vale a pena criar keys separadas para projetos diferentes, para facilitar o gerenciamento e o acompanhamento de uso.
:::
::::

### Iniciar o Codex e integrar a Zhipu

Com a key configurada, use os comandos de atalho fornecidos pelo x-cmd para iniciar.

::::ol
:::li Configurar a Zhipu via x-cmd
```bash
x zhipu init
# Ou defina manualmente: x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li Iniciar o Codex
```bash
x codex zhipu
```
:::
::::

Você também pode iniciar direto por variável de ambiente:

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## Integrando a MiniMax

### Obter uma API Key da MiniMax

::::ol
:::li Acesse o Console da MiniMax
Acesse o [Console da MiniMax](https://platform.minimaxi.com/user-center/basic-information/interface-key) para criar uma conta.
:::

:::li Crie uma API Key
Gere uma nova key nas configurações da sua conta.
:::
::::

### Iniciar o Codex e integrar o MiniMax-M3

Com a key configurada, use os comandos de atalho fornecidos pelo x-cmd para iniciar.

::::ol
:::li Configurar o MiniMax via x-cmd
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li Iniciar o Codex
```bash
x codex minimax
```
:::
::::

Você também pode iniciar direto por variável de ambiente:

```bash
export MINIMAX_API_KEY=”<your_minimax_api_key>”
x codex minimax
```

Depois de configurado, o Codex usa o modelo do provider correspondente para atender aos pedidos de programação. A interação é quase idêntica à dos modelos nativos do ChatGPT, sem nenhuma nova operação de linha de comando para aprender.
