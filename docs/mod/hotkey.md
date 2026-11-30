---
url: /mod/hotkey.md
---
# x hotkey

Bind keyboard shortcuts to useful widgets in Bash/Zsh



  co (Ctrl+X):          Send "command not found" errors to AI for help

  fzf-history (Ctrl+R): Fuzzy-search command history with FZF

  fzf-file (Ctrl+T):    Interactive file search with FZF

  fzf-cd (Alt+C):       Quick directory jumping with FZF


::: tip
Only supports Bash and Zsh environments
:::


## Examples

Try the co widget temporarily. Press Ctrl+X for AI help

```sh
x hotkey try co
```

Enable shortcuts permanently. Ctrl+R history, Ctrl+T files, Alt+C directories

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

Remove fzf-cd from startup. Still usable now, Alt+C ineffective after reopening shell

```sh
x hotkey unuse fzf-cd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hotkey try](/mod/hotkey/try.md) | Try shortcuts temporarily. Lost after reopening shell |
| [x hotkey use](/mod/hotkey/use.md) | Enable shortcuts permanently |
| [x hotkey unuse](/mod/hotkey/unuse.md) | Remove shortcuts from startup (current session still works, ineffective after reopening shell) |
| [x hotkey co](/mod/hotkey/co.md) | AI assistant widget configuration |
