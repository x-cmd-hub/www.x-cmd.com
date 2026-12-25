---
url: /pt-pt/mod/claude/cookbook-7.md
---

# Ferramenta de personalização do tema da barra de status do Claude Code - x claude stl com mais de 70 esquemas de cores

Usa o comando `x claude stl` para controlar a barra de status na parte inferior da interface de terminal do Claude Code, criando o teu ambiente pessoal de desenvolvimento imersivo no Claude Code.

- 📊 Visão geral de informações: a barra de status não é só decoração, é um painel. Ela mostra em tempo real o modelo atual, o consumo de tokens, o caminho de trabalho e o status do contexto, dando-te uma visão clara das informações do ambiente enquanto programa.
- 🎨 Definição de estilo: escape da interface predefinida. Alternando entre vários temas de cores como el, ice, dracula etc., tu integras o Claude Code ao esquema de cores do teu terminal.
- 🚀 Troca rápida: sem necessidade de ficheiros de configuração tediosos, apenas um comando para alternar livremente entre layouts e estilos diferentes, atendendo às necessidades estéticas de cada cenário.

## Tema predefinido (el)

Se quiseres usar o estilo do tema predefinido el (Elegant), basta executar o comando de configuração. Esta costuma ser a configuração inicial recomendada.

```bash
x claude stl setup
```

![1](/pt-pt/image/mod/claude.5_1.webp)

## Mais temas

O `x claude stl` oferece vários esquemas de cores populares. Usa o parâmetro `--theme` para especificar o tema da tua preferência.

### Tema Ice

Indicado para quem prefere uma interface fresca e de tons frios.

```bash
x claude stl setup --theme ice
```

![2](/pt-pt/image/mod/claude.5_2.webp)

### Tema Dracula

Tema escuro clássico de alto contraste, indicado para sessões longas de programação.

```bash
x claude stl setup --theme dracula
```

![3](/pt-pt/image/mod/claude.5_3.webp)

## Perguntas frequentes (FAQ)

### Q1: Quais temas são compatíveis?

O `x claude stl` tem hoje mais de 70 esquemas de cores cuidadosamente selecionados embebidos, cobrindo desde o clássico Solarized e o Monokai até os estilos modernos Dracula e Nord, o suficiente para atender às necessidades estéticas da maioria dos desenvolvedores.

Tu não precisas decorar todos os nomes de tema. Depois de digitar `x claude stl setup --theme`, prime a tecla TAB para ver e escolher entre todas as listas de temas compatíveis no momento.

### Q2: Preciso reiniciar o Claude Code depois de trocar de tema?

Não. O x-cmd procura oferecer uma experiência de configuração sem atrito. Em geral, depois de executar o comando e trocar o tema com sucesso, a configuração tem efeito imediato. Tu não precisas interromper o teu fluxo de trabalho nem reiniciar o Claude Code: o novo estilo da barra de status é apresentado instantaneamente na parte inferior do terminal.

### Q3: Posso personalizar totalmente as cores ou os layouts?

Os recursos de personalização pelo utilizador ainda não estão disponíveis.

O mecanismo atual baseia-se na troca rápida entre bibliotecas de temas de alta qualidade já prontas. Se a biblioteca de temas existente não atender às tuas necessidades, ou se tu quiseres ver incluído um esquema de cores específico, fica à vontade para [abrir uma Issue no repositório do projeto](https://github.com/x-cmd/x-cmd) — vamos considerar adicionar suporte em atualizações futuras.
