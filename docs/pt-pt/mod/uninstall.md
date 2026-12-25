---
url: /pt-pt/mod/uninstall.md
---
# x uninstall

Consulta rapidamente o software instalado em diferentes sistemas operativos e desinstala-o.


::: tip
Atualmente, apenas há suporte aos seguintes gestores de pacotes: brew, scoop, apt, dnf, apk, pacman, pixi, xpkg.
:::


## Exemplos

Usa a aplicação interativa para listar o software instalado e proceder à desinstalação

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x uninstall ls](/pt-pt/mod/uninstall/ls.md) | Listar o software instalado por gestores de pacotes do sistema e de terceiros |
| [x uninstall rm](/pt-pt/mod/uninstall/rm.md) | Desinstalar o software instalado pelo gestor de pacotes especificado |
| [x uninstall self](/pt-pt/mod/uninstall/self.md) | Desinstalar o x-cmd |
