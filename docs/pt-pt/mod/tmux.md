---
url: /pt-pt/mod/tmux.md
---
# x tmux

Um wrapper aprimorado do tmux que simplifica os fluxos de trabalho comuns. Fornece comandos mais convenientes e padrões sensatos para criar, gerenciar e alternar sessões, janelas e painéis no terminal.


::: info Estende as opções do 'tmux'.
Consulte `tmux --help` para mais informações.
:::

::: tip
Sem argumentos ou com `:session`, o quickenter é usado: nada é criado automaticamente; se já existir, anexa-se diretamente.
:::


## Utilização

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--setup` | Inicializa a configuração do x-cmd tmux (execute uma vez no primeiro uso) |
| `--clear` | Remove a linha de inicialização do x-cmd de ~/.tmux.conf |
| `--man` | Mostrar o manual do tmux |
| `--runmain` | Passa os argumentos restantes diretamente para o tmux do sistema |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tmux :](/pt-pt/mod/tmux/:.md) | Entrar rapidamente em uma sessão tmux (ex. `:<session>`) |
| [x tmux load](/pt-pt/mod/tmux/load.md) | Carregar o layout do tmux a partir de um arquivo de configuração JSON/YAML (padrão: ws.{yml,json} / tmux.{yml,json}) |
| [x tmux theme](/pt-pt/mod/tmux/theme.md) | Gerenciar os temas do tmux (ls / use / unuse / current / --app) |
| [x tmux msg](/pt-pt/mod/tmux/msg.md) | Atalho para o 'display-message' nativo do tmux |
| [x tmux pop](/pt-pt/mod/tmux/pop.md) | Atalho para o 'display-popup' nativo do tmux |
| [x tmux src](/pt-pt/mod/tmux/src.md) | Atalho para o 'source-file' nativo do tmux |
| [x tmux prompt](/pt-pt/mod/tmux/prompt.md) | Atalho para o 'command-prompt' nativo do tmux |
| [x tmux confirm](/pt-pt/mod/tmux/confirm.md) | Atalho para o 'confirm-before' nativo do tmux |
