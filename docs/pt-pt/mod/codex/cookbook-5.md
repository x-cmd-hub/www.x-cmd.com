---
url: /pt-pt/mod/codex/cookbook-5.md
---

# `x codex doubao` - Conectar o Codex ao Volcano Ark Coding Plan sem conta ChatGPT

O `x codex doubao` inicia o Codex com o Volcano Ark Coding Plan: não é preciso ter conta ChatGPT, e ele não edita o `~/.codex/config.toml`.

## Início rápido

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
x codex doubao
```

Se tu ainda não tens uma key, assina o [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) e depois cria uma key na [página de gestão de API keys](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey). O plano fica pronto logo após a compra, sem configuração separada de modelo ou de endpoint de inferência. Guarda a key de assinatura do Coding Plan como `codingapikey`, e não a `apikey` comum de pagamento por uso.

Na primeira execução, o x-cmd instala o Codex automaticamente, se necessário. Conversas, aprovação de comandos e políticas de sandbox funcionam igual ao Codex nativo.

Se preferires não gravar a key num ficheiro de configuração, passa por variável de ambiente:

```bash
export DOUBAO_API_KEY="<your Coding Plan API key>"
x codex doubao
```

Para a configuração interativa, executa `x doubao init` e preenche a key, o modelo e o proxy.

O modelo predefinido é o `doubao-seed-evolving`, e as requisições usam o endpoint dedicado do Coding Plan na Responses API.

## Trocar de modelo

O plano reúne vários modelos de programação conhecidos, e tu podes trocar a qualquer momento:

| Modelo | Posicionamento |
|------|------|
| `doubao-seed-evolving` | Padrão; encaminhamento Auto que escolhe o modelo por tarefa |
| `doubao-seed-2.1-pro` | Modelo de programação principal do Doubao |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | Leve e rápido, para tarefas do dia a dia |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | Série DeepSeek V4 |
| `glm-5.3` / `glm-5.3-flash` | Série GLM da Zhipu |
| `kimi-k3.1-pro` / `kimi-k3` | Série Kimi |

Para trocar, altera a configuração `model` no módulo doubao:

```bash
x doubao --cfg model=deepseek-v4-pro
```

Não é preciso digitar a key de novo; a mudança entra em vigor na próxima execução de `x codex doubao`. Para conferir a configuração guarda no momento:

```bash
x doubao --cfg cat
```

## Passar argumentos extras para o Codex

Os argumentos depois de `x codex doubao` são repassados como estão para o comando `codex`, então as flags usuais do Codex continuam a funcionar:

```bash
# Modo full-auto: só pedir aprovação quando um comando falhar
x codex doubao --full-auto

# Executar uma única tarefa de forma não interativa
x codex doubao exec "Adicione testes unitários para as funções utilitárias deste repositório"
```

## Perguntas frequentes (FAQ)

:::details O que é o Volcano Ark Coding Plan? {open}

É um serviço por assinatura da Volcano Engine: uma mensalidade fixa concede uma cota grande de uso em vez da cobrança por token. O plano reúne vários modelos de programação conhecidos — Doubao Seed, DeepSeek, GLM e Kimi — atrás de um endpoint dedicado compatível com o protocolo OpenAI Responses, então o Codex CLI funciona sem nenhuma alteração.
:::

:::details Por que `codingapikey` e não `apikey`? {open}

O Volcano Ark usa dois conjuntos de credenciais independentes. A `apikey` é a API key comum do endpoint de pagamento por uso `https://ark.cn-beijing.volces.com/api/v3`; a `codingapikey` é a key de assinatura do Coding Plan para o endpoint dedicado `https://ark.cn-beijing.volces.com/api/coding/v3`, com o consumo saindo da cota do plano. O `x codex doubao` lê a `codingapikey`; uma key comum faz a autenticação falhar.
:::

:::details Qual modelo é usado por defeito e como troco? {open}

A predefinição é o `doubao-seed-evolving`, o modelo Auto do Ark, que encaminha cada tarefa para um modelo subjacente adequado. Troca com `x doubao --cfg model=<model>`, por exemplo `x doubao --cfg model=deepseek-v4-pro`; a mudança entra em vigor na próxima vez que o `x codex doubao` for iniciado.
:::

:::details Preciso de uma conta ChatGPT? Funciona direto nas redes do chines continental? {open}

Não é preciso conta ChatGPT. O `x codex doubao` exige autenticação por API key na inicialização, então uma key do Coding Plan basta. O endpoint `ark.cn-beijing.volces.com` fica alojado na região de Pequim da Volcano Engine e é acessível direto do chines continental, sem proxy.
:::

:::details Como investigo uma falha de autenticação? {open}

Primeiro executa `x doubao --cfg cat` para confirmar que `codingapikey` e `model` estão salvos corretamente. Depois confirma que a key pertence a uma conta com uma assinatura ativa do Coding Plan — uma key comum de pagamento por uso não funciona no endpoint do plano. Por fim, verifica se o endpoint não foi alterado para `https://ark.cn-beijing.volces.com/api/v3`, que não consome a cota do plano.
:::

:::details Qual a diferença entre `x codex doubao` e `x codex ds`? {open}

O `x codex ds` conecta-se à API oficial do DeepSeek (`api.deepseek.com`) e a cobrança passa pela tua conta DeepSeek. O `x codex doubao` conecta-se ao Volcano Ark Coding Plan, em que o consumo sai da cota da tua assinatura, e o mesmo plano também oferece GLM, Kimi e outros modelos. Os dois iniciam com overrides de `--config` e não interfereem um no outro.
:::

:::details Qual a diferença para editar o `config.toml` na mão? {open}

O caminho manual do [guia oficial da Volcano Engine](https://www.volcengine.com/docs/82379/2556056) grava `model_provider`, `base_url`, `wire_api` e outros campos no `~/.codex/config.toml`, então voltar para o ChatGPT ou o DeepSeek exige outra edição. O `x codex doubao` usa `--config` para injetar o endpoint, o modelo e a `DOUBAO_API_KEY` do Coding Plan só para a execução atual. Ele não toca na configuração global do Codex e convive com o `x codex` e o [`x codex ds`](/pt-pt/mod/codex/cookbook-2.md).
:::
