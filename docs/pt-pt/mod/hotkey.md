---
url: /pt-pt/mod/hotkey.md
---
# x hotkey

Associar atalhos de teclado a widgets úteis no Bash/Zsh



  co (Ctrl+X):          Enviar erros "command not found" à IA para pedir ajuda

  fzf-history (Ctrl+R): Pesquisa difusa no histórico de comandos com FZF

  fzf-file (Ctrl+T):    Pesquisa interativa de ficheiros com FZF

  fzf-cd (Alt+C):       Navegação rápida entre diretórios com FZF


::: tip
Compatível apenas com ambientes Bash e Zsh
:::


## Exemplos

Testa o widget co temporariamente. Prime Ctrl+X para obter ajuda da IA

```sh
x hotkey try co
```

Ativa os atalhos permanentemente. Ctrl+R histórico, Ctrl+T ficheiros, Alt+C diretórios

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

Remove o fzf-cd do arranque. Ainda pode ser usado agora, Alt+C sem efeito depois de reabrir a shell

```sh
x hotkey unuse fzf-cd
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hotkey try](/pt-pt/mod/hotkey/try.md) | Testa os atalhos temporariamente. Perdem-se depois de reabrir a shell |
| [x hotkey use](/pt-pt/mod/hotkey/use.md) | Ativar atalhos permanentemente |
| [x hotkey unuse](/pt-pt/mod/hotkey/unuse.md) | Remove os atalhos do arranque (a sessão atual continua a funcionar, ficam sem efeito depois de reabrir a shell) |
| [x hotkey co](/pt-pt/mod/hotkey/co.md) | Configuração do widget de assistente de IA |
