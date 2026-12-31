---
url: /pt-br/mod/claude/cookbook-7.md
---

# Ferramenta de personalização do tema da barra de status do Claude Code - x claude stl com mais de 70 esquemas de cores

Use o comando `x claude stl` para controlar a barra de status na parte inferior da interface de terminal do Claude Code, criando o seu ambiente pessoal de desenvolvimento imersivo no Claude Code.

- 📊 Visão geral de informações: a barra de status não é só decoração, é um painel. Ela mostra em tempo real o modelo atual, o consumo de tokens, o caminho de trabalho e o status do contexto, dando a você uma visão clara das informações do ambiente enquanto programa.
- 🎨 Definição de estilo: escape da interface padrão. Alternando entre vários temas de cores como el, ice, dracula etc., você integra o Claude Code ao esquema de cores do seu terminal.
- 🚀 Troca rápida: sem necessidade de arquivos de configuração tediosos, apenas um comando para alternar livremente entre layouts e estilos diferentes, atendendo às necessidades estéticas de cada cenário.

## Tema padrão (el)

Se quiser usar o estilo do tema padrão el (Elegant), basta rodar o comando de configuração. Esta costuma ser a configuração inicial recomendada.

```bash
x claude stl setup
```

![1](/pt-br/image/mod/claude.5_1.webp)

## Mais temas

O `x claude stl` oferece vários esquemas de cores populares. Use o parâmetro `--theme` para especificar o tema de sua preferência.

### Tema Ice

Indicado para quem prefere uma interface fresca e de tons frios.

```bash
x claude stl setup --theme ice
```

![2](/pt-br/image/mod/claude.5_2.webp)

### Tema Dracula

Tema escuro clássico de alto contraste, indicado para sessões longas de programação.

```bash
x claude stl setup --theme dracula
```

![3](/pt-br/image/mod/claude.5_3.webp)

## Perguntas frequentes (FAQ)

### Q1: Quais temas são suportados?

O `x claude stl` tem hoje mais de 70 esquemas de cores cuidadosamente selecionados embutidos, cobrindo desde o clássico Solarized e o Monokai até os estilos modernos Dracula e Nord, o suficiente para atender às necessidades estéticas da maioria dos desenvolvedores.

Você não precisa decorar todos os nomes de tema. Depois de digitar `x claude stl setup --theme`, aperte a tecla TAB para ver e escolher entre todas as listas de temas suportados no momento.

### Q2: Preciso reiniciar o Claude Code depois de trocar de tema?

Não. O x-cmd busca oferecer uma experiência de configuração sem atrito. Em geral, depois de rodar o comando e trocar o tema com sucesso, a configuração tem efeito imediato. Você não precisa interromper o seu fluxo de trabalho nem reiniciar o Claude Code: o novo estilo da barra de status é apresentado instantaneamente na parte inferior do terminal.

### Q3: Posso personalizar totalmente as cores ou os layouts?

Os recursos de personalização pelo usuário ainda não estão disponíveis.

O mecanismo atual se baseia na troca rápida entre bibliotecas de temas de alta qualidade já prontas. Se a biblioteca de temas existente não atender às suas necessidades, ou se você quiser ver incluído um esquema de cores específico, fique à vontade para [abrir uma Issue no repositório do projeto](https://github.com/x-cmd/x-cmd) — vamos considerar adicionar suporte em atualizações futuras.
