---
url: /pt-br/mod/ascii.md
---
# x ascii

O módulo ascii foi projetado para lidar com tarefas relacionadas ao ASCII, como consultar a tabela de códigos ASCII e exibir caracteres, imagens e fogos de artifício em arte ASCII.

Exceto pelo subcomando table, implementado em shell/awk, os demais comandos usam pkg ou npm para serem baixados e executados sob demanda; por exemplo, cfont e map usam módulos hospedados no npm e são baixados e executados sob demanda com privilégios mínimos por meio do deno.

## Exemplo

Exemplo: exibir a tabela de códigos ASCII

```sh
x ascii table
```

Exemplo: exibir os códigos ASCII das letras minúsculas

```sh
x ascii table lower
```

Exemplo: exibir o código ASCII de Ctrl-A

```sh
x ascii table ^A
```

Exemplo: exibir o caractere correspondente ao hexadecimal 0x41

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

Exemplo: centralizar o texto com fundo vermelho

```sh
x ascii cfont x-cmd -a center -b red
```

Exemplo: exibir a animação de fogos de artifício ASCII demo 1

```sh
x ascii firework -d 1
```

Exemplo: desenhar o gráfico de linhas ASCII para 1-10

```sh
seq 1 10 | x ascii graph
```

Exemplo: exibir o mapa-múndi ASCII no terminal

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ascii table](/pt-br/mod/ascii/table.md) | Consultar a tabela de códigos ASCII |
| [x ascii cfonts](/pt-br/mod/ascii/cfonts.md) | Transformar uma string em arte ASCII |
| [x ascii imagec](/pt-br/mod/ascii/imagec.md) | Transformar uma imagem em arte ASCII usando o ascii-image-converter |
| [x ascii map](/pt-br/mod/ascii/map.md) | Dê uma olhada no mapa-múndi |
| [x ascii graph](/pt-br/mod/ascii/graph.md) | Desenhar um gráfico de linhas ASCII |
| [x ascii mermaid](/pt-br/mod/ascii/mermaid.md) | Renderizar gráficos Mermaid dentro do terminal |
| [x ascii firework](/pt-br/mod/ascii/firework.md) | Baixar e executar o firework-rs para simular fogos de artifício em arte ASCII (Pressione esc para sair do programa) |
