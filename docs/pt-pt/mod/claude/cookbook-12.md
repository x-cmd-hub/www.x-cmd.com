---
url: /pt-pt/mod/claude/cookbook-12.md
---

# Conectar o Claude Code ao Volcano Ark Coding Plan

O [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) é um pacote de programação com IA por assinatura da Volcano Engine, o braço de nuvem da ByteDance. Uma mensalidade fixa compra uma cota grande de requisições — oficialmente várias vezes a cota incluída no Claude Pro — e ele funciona com ferramentas de programação conhecidas como Claude Code, Cursor e Cline.

O `x claude doubao` já traz o endpoint, a key e a configuração de modelo prontos. Não é preciso ter conta na Anthropic nem editar `~/.claude/settings.json` na mão: um comando lança o Claude Code usando o plano.

## Início rápido

### Etapa 1: assinar o Coding Plan e obter uma API key

::::ol
:::li Assinar o Coding Plan
Abre a página do [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) e faz a assinatura (o plano Lite começa com um preço promocional de CN¥9.9).
:::

:::li Criar uma API key
Cria uma key na [página de gestão de API keys do Volcano Ark](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey). Certifica-te de que a key pertence a uma conta com o **Coding Plan** ativado.
:::
::::

### Etapa 2: configurar a API key

O Coding Plan usa uma chave de configuração própria, `codingapikey` (separada da `apikey` de pagamento por uso):

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
```

O assistente interativo configura tudo de uma vez:

```bash
x doubao init
```

### Etapa 3: iniciar o Claude Code

```bash
x claude doubao
```

É isso. A partir de agora, toda conversa, chamada de ferramenta e tarefa de subagente executa no Volcano Ark Coding Plan, com a mesma interface do Claude Code de sempre.

## Trocar de modelo

O plano não se limita aos modelos Doubao. Vários modelos de programação conhecidos ficam disponíveis com uma única assinatura:

| Modelo | Posicionamento |
|------|------|
| `doubao-seed-evolving` | Padrão; encaminhamento Auto que escolhe o modelo por tarefa |
| `doubao-seed-2.1-pro` | Modelo de programação principal do Doubao |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | Leve e rápido, para tarefas do dia a dia |
| `deepseek-v4-pro` / `deepseek-v4-flash` | Série DeepSeek V4 |
| `glm-5.3` / `glm-5.3-flash` | Série GLM da Zhipu |
| `kimi-k3.1-pro` / `kimi-k3` | Série Kimi |

Para mudar o modelo, altera a configuração no módulo doubao:

```bash
x doubao --cfg model=deepseek-v4-pro
```

A mudança entra em vigor na próxima execução de `x claude doubao` — não é preciso digitar a key de novo.

## Definir como padrão

Para fazer o comando `claude` também passar pelo Volcano Ark, executa:

```bash
x claude use doubao
```

A configuração é gravada em `~/.claude/settings.json` e, a partir daí, toda abertura do Claude Code usa o Coding Plan automaticamente. Para voltar à API oficial da Anthropic, executa `x claude unuse`.

## Perguntas frequentes (FAQ)

### Q: O que é o Volcano Ark Coding Plan?

É um serviço por assinatura da Volcano Engine: uma mensalidade fixa concede uma cota grande de uso em vez da cobrança por token. O plano reúne vários modelos conhecidos — Doubao Seed, DeepSeek, GLM e Kimi — atrás de um endpoint compatível com a API da Anthropic, então o Claude Code funciona sem nenhuma alteração.

### Q: Por que `codingapikey` e não `apikey`?

O Volcano Ark usa dois conjuntos de credenciais independentes:

- `apikey`: uma API key comum para o endpoint de pagamento por uso;
- `codingapikey`: a key de assinatura do Coding Plan para o endpoint dedicado `https://ark.cn-beijing.volces.com/api/coding`, consumida da cota do plano.

O `x claude doubao` lê a `codingapikey`. Usar uma key comum faz a autenticação falhar.

### Q: O que o `x claude doubao` configura por baixo dos panos?

Ele injeta o ambiente abaixo apenas naquela execução; a configuração global fica intacta:

| Configuração | Valor |
|---------|-------|
| Endpoint da API | `https://ark.cn-beijing.volces.com/api/coding` |
| Modelo principal | `doubao-seed-evolving` (substitui com `x doubao --cfg model=`) |
| Modelo do subagente | Igual ao modelo principal |
| Esforço de raciocínio | `auto` (decidido pelo encaminhamento Auto) |

### Q: Funciona direto do chino continental?

Sim. O endpoint fica alojado na região de Pequim da Volcano Engine (`ark.cn-beijing.volces.com`), então é acedido sem proxy e com latência estável.

### Q: Como verifico o uso ou investigo problemas de autenticação?

Primeiro confirma que a key foi guarda corretamente:

```bash
x doubao --cur codingapikey model
```

Se ele informar que a key está a faltar, executa `x doubao --cfg codingapikey=<key>` de novo. Se a autenticação falhar, confirma que a conta da key tem uma assinatura ativa do Coding Plan e não apenas saldo de pagamento por uso.
