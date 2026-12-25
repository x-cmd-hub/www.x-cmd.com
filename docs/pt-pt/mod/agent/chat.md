---
url: /pt-pt/mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

Iniciar conversa interativa com IA com reutilização de sessão e associação de workspace


::: tip chat é um modo de conversa interativa que inicia a interface nativa da ferramenta de IA
Ideal para comunicação de múltiplos turnos, esclarecimento gradual e exploração em tempo real
:::

::: tip
--workspace associa um diretório de trabalho; a IA inicia nele e lê AGENTS.md

--reference-workspace referencia um workspace externo como contexto apenas de leitura
:::


## Exemplos

Exemplo: iniciar chat interativo com IA

```sh
x agent chat
```

Exemplo: iniciar chat dentro de um workspace

```sh
x agent chat --workspace ./myproject
```

Exemplo: desativar o modo de raciocínio para poupar tokens

```sh
x agent chat --no-thinking
```

## Utilização

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Conteúdo opcional do prompt inicial, enviado antes de entrar na interface interativa |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--harness` |  | Especificar a ferramenta de IA (substitui a configuração predefinida) |
| `-f`, `--file` |  | Anexar um ficheiro ao prompt inicial (pode ser usado várias vezes) |
| `--workspace` |  | Associar um diretório de trabalho; a IA inicia nele e lê o contexto |
| `--reference-workspace` |  | Referenciar um workspace externo como contexto apenas de leitura |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--pipe` | Ler conteúdo do stdin/pipe para anexar ao prompt inicial |
| `--no-thinking` | Ignorar o processo de raciocínio da IA e mostrar o resultado diretamente (poupa tokens) |
