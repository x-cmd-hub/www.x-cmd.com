---
url: /pt-pt/mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.en.json" size="large" />

# x theme (1) - Embeleze o teu terminal

## Prévia interativa de temas do terminal

O módulo `x theme` pode ser usado para modificar os estilos de exibição do prompt da linha de comandos e os esquemas de cores dos componentes interativos do `x-cmd`, deixando o terminal mais agradável aos olhos e personalizado.

Basta executar o comando abaixo para abrir o APP interativo e navegar pelos diferentes temas de terminal de forma intuitiva:

```sh
x theme
```

![x theme](/pt-pt/image/mod/theme.1_1.webp)

- No APP interativo, tu podes selecionar e ajustar os temas com praticidade:
    - A **parte superior** exibe a lista de temas:
        - A **mais à esquerda** estão as categorias de tema, como `cvus`, `scv` etc.;
        - A **parte do meio** representa os esquemas de combinação de componentes, como `el` para o estilo conciso, `dracula` para o estilo escuro;
        - A **mais à direita** estão os esquemas de cor, como `blue-1`, `orange-2` etc.
    - A **parte inferior** exibe o efeito de prévia em tempo real do tema atualmente selecionado, deixando-te experimentar antes de aplicar.

## Ver o tema em uso

A nomenclatura dos temas segue o formato `<component_scheme/color_scheme>`, como `el/1`, `el/blue-2`.

`el` representa o esquema de combinação de componentes, `blue` representa o azul como tom principal, `1` representa cores mais claras e `2` representa cores mais escuras.

```sh
x theme current
```

![x theme current](/pt-pt/image/mod/theme.1_2.webp)

## Definir um tema

O módulo `x theme` tem `120+` temas embebidos. Tu podes usar o comando `x theme ls -a` para ver rapidamente todos os temas disponíveis.

Se quiseres trocar o tema do terminal, usa o comando `x theme use` para aplicar um novo tema no ambiente global:

::::ul
::: li Aplicar o tema `el`

```sh
x theme use el
```

:::
::: li Aplicar o tema `dracula/orange-1`

```sh
x theme use dracula/orange-1
```

:::
::: li Modo de tema aleatório

```sh
x theme use random
```

:::
::::

![x theme use random](/pt-pt/image/mod/theme.1_3.webp)

::: tip
O `random` mencionado acima é um modo de tema aleatório que seleciona automaticamente um tema diferente a cada nova sessão de shell, mantendo a interface do terminal sempre nova. (Considera um tema de easter egg~)
:::

---
[Mais] Para mais informações sobre o módulo theme, visita o site oficial do x-cmd - x-cmd.com/mod/theme
