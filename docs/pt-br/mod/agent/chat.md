---
url: /pt-br/mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

Iniciar conversa interativa com IA com reutilização de sessão e vinculação de workspace


::: tip chat é um modo de conversa interativa que inicia a interface nativa da ferramenta de IA
Ideal para comunicação de múltiplos turnos, esclarecimento gradual e exploração em tempo real
:::

::: tip
--workspace vincula um diretório de trabalho; a IA inicia nele e lê AGENTS.md

--reference-workspace referencia um workspace externo como contexto somente leitura
:::


## Exemplo

Exemplo: iniciar chat interativo com IA

```sh
x agent chat
```

Exemplo: iniciar chat dentro de um workspace

```sh
x agent chat --workspace ./myproject
```

Exemplo: desativar o modo de raciocínio para economizar tokens

```sh
x agent chat --no-thinking
```

## Uso

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Conteúdo opcional do prompt inicial, enviado antes de entrar na interface interativa |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--harness` |  | Especificar a ferramenta de IA (substitui a configuração padrão) |
| `-f`, `--file` |  | Anexar um arquivo ao prompt inicial (pode ser usado várias vezes) |
| `--workspace` |  | Vincular um diretório de trabalho; a IA inicia nele e lê o contexto |
| `--reference-workspace` |  | Referenciar um workspace externo como contexto somente leitura |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--pipe` | Ler conteúdo de stdin/pipe para anexar ao prompt inicial |
| `--no-thinking` | Ignorar o processo de raciocínio da IA e exibir o resultado diretamente (economiza tokens) |
