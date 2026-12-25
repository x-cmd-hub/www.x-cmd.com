---
url: /pt-pt/mod/gh/cookbook-1.md
---

# Uso básico


::: tip
Por que reinventar a roda? Quais são as vantagens em relação ao gh?
:::

1. O `x gh` é usado internamente há bastante tempo (desde 2021), com muitos recursos integrados.
2. Ocupa menos espaço: está integrado ao pacote de instalação de 1MB do x-cmd e só depende do curl.
3. Queremos uma TUI e uma interação mais consistentes. Usamos o mesmo design para completar a CLI de gitlab, gitee, codeberg, gitea e forgejo.

## O pkg do x-cmd traz o pacote gh

Repara que o x-cmd também deixa fácil usar o comando gh oficial:

::::ul
::: li Ativar o pacote `gh` oficial

```bash
x env use gh
```
:::

::: li Testar o `gh` na sessão atual

```bash
x env try gh  # Ou ativar apenas na sessão atual
```
:::
::::
