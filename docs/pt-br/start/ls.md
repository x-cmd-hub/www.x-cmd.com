---
url: /pt-br/start/ls.md
---

# ls -- navegação de arquivos

Navegar e gerenciar arquivos são tarefas frequentes. Além de incluir yazi, eza, lf e ranger, o x-cmd também desenvolveu o `ls` e o `stat`, que dependem apenas de shell/awk, mais o `ll` baseado no fzf.

Ferramentas diferentes atendem a cenários diferentes — escolha conforme a necessidade real.

## Módulos do x-cmd

::::ul
:::li módulo ls
- Depende apenas de shell/awk, sem dependências de terceiros
- Disponível já com o pacote central do x-cmd de 1MB
- Bom para navegar em diretórios profundos, como árvores de código de projetos Java
:::

:::li módulo stat
- Depende apenas de shell/awk
- Mostra o estado detalhado dos arquivos
:::

:::li módulo ll
- Depende do fzf (baixado automaticamente)
- Bom para buscar e localizar arquivos em pastas grandes
- Navegação rápida com as setas
- Pré-visualização dos dados com ferramentas de uso geral (jq, yq, bat etc.)
:::
::::

## Ferramentas do pkg

### eza

O eza é o sucessor do exa, escrito em Rust, com suporte a vários modos de navegação.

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

Um gerenciador de arquivos de terminal escrito em Rust.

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

Um gerenciador de arquivos escrito em Python.

## Localização de arquivos em larga escala

- **find**: comando de busca tradicional
- **fd**: alternativa ao find, mais amigável ao usuário
- **rg**: busca recursiva no conteúdo dos arquivos

## Gerando árvores de diretórios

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

Ferramentas diferentes atendem a cenários diferentes:

| Cenário | Ferramenta recomendada |
|----------|------------------|
| Navegação leve | ls, stat |
| Busca em conjuntos grandes de arquivos | ll |
| Listagem moderna | eza |
| Gerenciador de arquivos completo | yazi, lf, ranger |
| Árvores de diretórios | tree, eza -T |
| Encontrar arquivos | fd, rg |

O x-cmd baixa a barreira de instalação, permitindo que os usuários escolham a ferramenta certa para o seu cenário com mais liberdade.
