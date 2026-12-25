---
url: /pt-pt/start/ls.md
---

# ls -- Navegação de ficheiros

Navegar e gerir ficheiros são tarefas frequentes. Para além de incluir yazi, eza, lf e ranger, o x-cmd desenvolveu também o `ls` e o `stat`, que dependem apenas de shell/awk, a que se junta o `ll`, baseado no fzf.

Ferramentas diferentes servem para cenários diferentes — escolhe conforme a necessidade real.

## Módulos do x-cmd

::::ul
:::li módulo ls
- Depende apenas de shell/awk, sem dependências de terceiros
- Já disponível no pacote central do x-cmd (1MB)
- Bom para navegar em diretórios profundos, como árvores de código-fonte de projetos em Java
:::

:::li módulo stat
- Depende apenas de shell/awk
- Mostra o estado detalhado dos ficheiros
:::

:::li módulo ll
- Depende do fzf (descarregado automaticamente)
- Bom para procurar e localizar ficheiros em pastas grandes
- Navegação rápida com as setas
- Pré-visualização dos dados com ferramentas de uso geral (jq, yq, bat etc.)
:::
::::

## Ferramentas do pkg

### eza

O eza é o sucessor do exa, escrito em Rust, que oferece vários modos de navegação.

```bash
x eza
```

```bash
x env use eza
eza
```

### yazi

```bash
x yazi
```

Um gestor de ficheiros para o terminal, escrito em Rust.

### lf

```bash
x lf
```

Ou

```bash
x env use lf
lf
```

### ranger

Um gestor de ficheiros escrito em Python.

## Localização de ficheiros em larga escala

- **find**: comando de pesquisa tradicional
- **fd**: alternativa ao find, mais amigável ao utilizador
- **rg**: pesquisa recursiva no conteúdo dos ficheiros

## Gerar árvores de diretórios

### comando tree

```bash
x cosmo tree
```

### eza --tree

```bash
x eza --tree
x eza -T
```

## Resumo

Ferramentas diferentes servem para cenários diferentes:

| Cenário | Ferramenta recomendada |
|----------|------------------|
| Navegação leve | ls, stat |
| Pesquisa em conjuntos grandes de ficheiros | ll |
| Listagem moderna | eza |
| Gestor de ficheiros completo | yazi, lf, ranger |
| Árvores de diretórios | tree, eza -T |
| Encontrar ficheiros | fd, rg |

O x-cmd baixa a barreira da instalação, permitindo que os utilizadores escolham, com mais liberdade, a ferramenta certa para o seu cenário.
