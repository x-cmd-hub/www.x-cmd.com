---
url: /pt-pt/mod/tmux.md
---
# x tmux

Um wrapper melhorado do tmux que simplifica os fluxos de trabalho comuns. Fornece comandos mais convenientes e predefinições sensatas para criar, gerir e alternar entre sessões, janelas e painéis no terminal.


::: info Estende as opções do 'tmux'.
Consulta `tmux --help` para mais informações.
:::

::: tip
Sem argumentos ou com `:session`, é usado o quickenter: nada é criado automaticamente; se já existir, liga-se diretamente.
:::


## Utilização

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--setup` | Inicializa a configuração do x-cmd tmux (executa uma vez na primeira utilização) |
| `--clear` | Remove a linha de arranque do x-cmd de ~/.tmux.conf |
| `--man` | Mostrar o manual do tmux |
| `--runmain` | Passa os argumentos restantes diretamente para o tmux do sistema |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tmux :](/pt-pt/mod/tmux/:.md) | Entrar rapidamente numa sessão tmux (ex. `:<session>`) |
| [x tmux load](/pt-pt/mod/tmux/load.md) | Carregar o layout do tmux a partir de um ficheiro de configuração JSON/YAML (predefinição: ws.{yml,json} / tmux.{yml,json}) |
| [x tmux theme](/pt-pt/mod/tmux/theme.md) | Gerir os temas do tmux (ls / use / unuse / current / --app) |
| [x tmux msg](/pt-pt/mod/tmux/msg.md) | Atalho para o 'display-message' nativo do tmux |
| [x tmux pop](/pt-pt/mod/tmux/pop.md) | Atalho para o 'display-popup' nativo do tmux |
| [x tmux src](/pt-pt/mod/tmux/src.md) | Atalho para o 'source-file' nativo do tmux |
| [x tmux prompt](/pt-pt/mod/tmux/prompt.md) | Atalho para o 'command-prompt' nativo do tmux |
| [x tmux confirm](/pt-pt/mod/tmux/confirm.md) | Atalho para o 'confirm-before' nativo do tmux |
