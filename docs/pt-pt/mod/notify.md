---
url: /pt-pt/mod/notify.md
---
# x notify

Enviar notificações de desktop multiplataforma usando o backend nativo do sistema operacional (macOS, Linux, Windows / WSL)


::: tip
Dependências do backend: osascript no macOS, notify-send (libnotify) no Linux, PowerShell no Windows / WSL.
:::

::: tip
Aspas e barras invertidas em msg e title são escapadas automaticamente por plataforma.
:::

::: tip
`display notification` no macOS não oferece suporte a ícones personalizados; --icon é ignorado no macOS.
:::


## Exemplos

Exemplo: Enviar uma notificação com o título padrão

```sh
x notify "build finished"
```

Exemplo: Usar um título de notificação personalizado

```sh
x notify --title "Build" "build finished"
```

Exemplo: Usar um ícone personalizado no Linux/Windows

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## Utilização

```sh
x notify <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Mensagem de notificação |
