---
url: /pt-pt/mod/ascii/cookbook-1.md
---

# x ascii - Arte ASCII e ferramentas

O módulo `x ascii` oferece uma série de comandos para tarefas relacionadas a ASCII, como consultar tabelas ASCII, gerar texto em arte ASCII, converter imagens em arte ASCII, desenhar gráficos de linhas ASCII, renderizar diagramas Mermaid e simular fogos de artifício em arte ASCII.

## Consultar a tabela ASCII

Usa o subcomando `table` para consultar a tabela ASCII. Este comando tem suporte a vários formatos de saída e consegue filtrar faixas específicas de caracteres conforme a necessidade.

::::ul
::: li Emitir a tabela ASCII em CSV

```bash
# Emitir a tabela ASCII no formato CSV
x ascii table --csv
```

:::
::: li Listar os códigos das letras minúsculas

```bash
# Listar os códigos ASCII de todas as letras minúsculas
x ascii table lower
```

:::
::: li Consultar Ctrl-A

```bash
# Retornar o código ASCII de Ctrl-A
x ascii table ^A
```

:::
::: li Consultar `0x11`

```bash
# Retornar o código ASCII de 0x11
x ascii table 0x11
```

:::
::::

## Gerar texto em arte ASCII

O subcomando `cfonts` (ou `cfont`) converte texto em arte ASCII. Tu podes personalizar fontes, cores, cores de fundo e o alinhamento do texto.

::::ul
::: li Renderizar `x-cmd` como arte ASCII

```bash
# Converter a string "x-cmd" em arte ASCII
x ascii cfont x-cmd
```

:::
::: li Gradiente `red,blue`

```bash
# Converter "x-cmd" em arte ASCII com gradiente vermelho e azul
x ascii cfont x-cmd -g red,blue
```

:::
::: li Fundo vermelho, centralizado

```bash
# Converter "x-cmd" em arte ASCII com fundo vermelho e alinhamento centralizado
x ascii cfont x-cmd -a center -b red
```

:::
::::

## Converter imagem em arte ASCII

O subcomando `imagec` usa o `ascii-image-converter` para converter imagens em arte ASCII. Tu precisas informar o caminho do ficheiro de imagem como argumento.

::::ul
::: li Converter imagem em arte ASCII

```bash
# Converter a imagem em arte ASCII (substitui <image_path> pelo teu caminho)
x ascii imagec <image_path>
```

:::
::::

::: tip
Substitui `<image_path>` pelo caminho real do teu ficheiro de imagem. Formatos comuns como PNG, JPG e GIF são compatíveis.
:::

## Desenhar gráficos de linhas ASCII

O subcomando `graph` desenha gráficos de linhas ASCII com base nos dados de entrada. Os dados de entrada são normalmente uma coluna de valores, como a gerada pelo comando `seq`.

::::ul
::: li Gráfico de linhas ASCII simples

```bash
# Desenhar um gráfico de linhas ASCII simples
seq 1 10 | x ascii graph
```

:::
::::

## Renderizar diagramas Mermaid

O subcomando `mermaid` permite renderizar diagramas Mermaid no terminal. Tu precisas fornecer o código Mermaid como entrada.

::: tip
O código Mermaid normalmente é passado ao comando por pipe, por exemplo:
```bash
echo 'graph TD; A-->B;' | x ascii mermaid
```
:::

## Simular fogos de artifício em arte ASCII

O subcomando `firework` descarrega e executa o `firework-rs` para simular fogos de artifício em arte ASCII. Tu podes escolher efeitos de demonstração diferentes.

::::ul
::: li Demo 1 de fogos de artifício

```bash
# Exibir fogos de artifício em arte ASCII usando a demo 1
x ascii firework -d 1
```

:::
::::

::: warning
Pressiona `esc` para sair do programa de fogos de artifício
:::

## Resumo

O módulo `x ascii` oferece um conjunto rico de ferramentas para ajudar-te a criar e processar várias obras em arte ASCII. De consultas simples de códigos ASCII à conversão complexa de imagens e à simulação de fogos de artifício, este módulo oferece interfaces de linha de comandos convenientes.

Visita [https://x-cmd.com/mod/ascii](https://x-cmd.com/mod/ascii) para mais informações.
