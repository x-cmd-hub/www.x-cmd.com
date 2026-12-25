---
url: /pt-pt/mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - Interface interativa e gestão de mirrors

## Pesquisa interativa de software

Ao executar o comando `x brew`, o **x-cmd** oferece um APP interativo baseado em `fzf` onde tu podes procurar várias ferramentas de software e informações de instalação.

```sh
x brew
```

![x brew](/pt-pt/image/mod/brew.1_1.webp)

No APP interativo, a coluna da esquerda mostra os nomes dos pacotes das ferramentas de software e o painel à direita exibe informações de instalação como versão e dependências.

## Trocar a fonte de mirror do Homebrew

O `x brew` usa o ficheiro `$HOMEBREW_PREFIX/etc/homebrew/brew.env` para configurar as fontes de download do `Homebrew`.

Usa o comando a seguir para definir a fonte de download do `Homebrew` como o mirror da Universidade Tsinghua:

```sh
x brew mirror set tuna
```

Além disso, o `x brew` permite configurar mirrors da Alibaba Cloud, da USTC e de outros. Tu podes executar `x brew mirror ls` para vê-los.

## Comandos comuns

::::ul
:::li Instalar um pacote
```sh
x brew install node
```
:::

:::li Procurar um pacote
```sh
x brew search python
```
:::

:::li Listar os instalados
```sh
x brew list
```
:::

:::li Atualizar todos
```sh
x brew upgrade all
```
:::
::::

::: tip
Downloads lentos com o Homebrew no macOS? Experimenta `x brew mirror set tuna` para trocar para o mirror da Tsinghua!
:::

---
[Mais] Para saber mais sobre o módulo brew, visita o site oficial do x-cmd - x-cmd.com/mod/brew
