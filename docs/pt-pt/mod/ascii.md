---
url: /pt-pt/mod/ascii.md
---
# x ascii

O módulo ascii foi concebido para lidar com tarefas relacionadas com ASCII, como consultar a tabela de códigos ASCII e apresentar caracteres, imagens e fogo de artifício em arte ASCII.

À exceção do subcomando table, implementado em shell/awk, os restantes comandos usam pkg ou npm para serem descarregados e executados a pedido; por exemplo, cfont e map usam módulos alojados no npm, que são descarregados e executados a pedido com privilégios mínimos através do deno.

## Exemplos

Exemplo: mostrar a tabela de códigos ASCII

```sh
x ascii table
```

Exemplo: mostrar os códigos ASCII das letras minúsculas

```sh
x ascii table lower
```

Exemplo: mostrar o código ASCII de Ctrl-A

```sh
x ascii table ^A
```

Exemplo: mostrar o carácter correspondente ao hexadecimal 0x41

```sh
x ascii table 0x41
```

Exemplo: converter 'x-cmd' em arte ASCII

```sh
x ascii cfont x-cmd
```

Exemplo: criar arte ASCII com gradiente vermelho-azul

```sh
x ascii cfont x-cmd -g red,blue
```

Exemplo: centrar o texto com fundo vermelho

```sh
x ascii cfont x-cmd -a center -b red
```

Exemplo: mostrar a animação de fogo de artifício ASCII demo 1

```sh
x ascii firework -d 1
```

Exemplo: desenhar o gráfico de linhas ASCII de 1 a 10

```sh
seq 1 10 | x ascii graph
```

Exemplo: mostrar o mapa-múndi ASCII no terminal

```sh
x ascii map
```

Exemplo: converter uma imagem em arte ASCII

```sh
x ascii imagec photo.jpg
```

Exemplo: renderizar um diagrama Mermaid no terminal

```sh
x ascii mermaid
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ascii table](/pt-pt/mod/ascii/table.md) | Consultar a tabela de códigos ASCII |
| [x ascii cfonts](/pt-pt/mod/ascii/cfonts.md) | Transformar uma string em arte ASCII |
| [x ascii imagec](/pt-pt/mod/ascii/imagec.md) | Transformar uma imagem em arte ASCII usando o ascii-image-converter |
| [x ascii map](/pt-pt/mod/ascii/map.md) | Vê o mapa-múndi |
| [x ascii graph](/pt-pt/mod/ascii/graph.md) | Desenhar um gráfico de linhas ASCII |
| [x ascii mermaid](/pt-pt/mod/ascii/mermaid.md) | Renderizar gráficos Mermaid dentro do terminal |
| [x ascii firework](/pt-pt/mod/ascii/firework.md) | Descarregar e executar o firework-rs para simular fogo de artifício em arte ASCII (Prime esc para sair do programa) |
