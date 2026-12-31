---
url: /pt-br/mod/hotkey.md
---
# x hotkey

Associar atalhos de teclado a widgets úteis no Bash/Zsh



  co (Ctrl+X):          Enviar erros "command not found" para a IA pedir ajuda

  fzf-history (Ctrl+R): Busca difusa no histórico de comandos com FZF

  fzf-file (Ctrl+T):    Busca interativa de arquivos com FZF

  fzf-cd (Alt+C):       Navegação rápida entre diretórios com FZF


::: tip
Suporta apenas ambientes Bash e Zsh
:::


## Exemplo

Teste o widget co temporariamente. Pressione Ctrl+X para ajuda da IA

```sh
x hotkey try co
```

Ative os atalhos permanentemente. Ctrl+R histórico, Ctrl+T arquivos, Alt+C diretórios

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

Remova o fzf-cd do início. Ainda utilizável agora, Alt+C inefetivo após reabrir o shell

```sh
x hotkey unuse fzf-cd
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hotkey try](/pt-br/mod/hotkey/try.md) | Teste os atalhos temporariamente. Perdidos após reabrir o shell |
| [x hotkey use](/pt-br/mod/hotkey/use.md) | Ativar atalhos permanentemente |
| [x hotkey unuse](/pt-br/mod/hotkey/unuse.md) | Remova os atalhos do início (a sessão atual continua funcionando, inefetivos após reabrir o shell) |
| [x hotkey co](/pt-br/mod/hotkey/co.md) | Configuração do widget de assistente de IA |
