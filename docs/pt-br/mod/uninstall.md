---
url: /pt-br/mod/uninstall.md
---
# x uninstall

Consulte rapidamente o software instalado em diferentes sistemas operacionais e desinstale-o.


::: tip
Atualmente, apenas os seguintes gerenciadores de pacotes são suportados: brew, scoop, apt, dnf, apk, pacman, pixi, xpkg.
:::


## Exemplo

Use o aplicativo interativo para listar o software instalado e realizar a desinstalação

```sh
x uninstall
```

Desinstalar o bat instalado pelo brew

```sh
x uninstall brew bat
```

Desinstalar o x-cmd

```sh
x uninstall self
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x uninstall ls](/pt-br/mod/uninstall/ls.md) | Listar o software instalado por gerenciadores de pacotes do sistema e de terceiros |
| [x uninstall rm](/pt-br/mod/uninstall/rm.md) | Desinstalar o software instalado pelo gerenciador de pacotes especificado |
| [x uninstall self](/pt-br/mod/uninstall/self.md) | Desinstalar o x-cmd |
