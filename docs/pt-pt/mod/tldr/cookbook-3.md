---
url: /pt-pt/mod/tldr/cookbook-3.md
---

# Ecossistema de clientes tldr e escolhas

O x-cmd oferece vários visualizadores de tldr para linha de comandos, mas, por causa da configurabilidade e da riqueza do ecossistema, clientes oficiais como o tlrc oferecem mais vantagens.

## Clientes tldr oficialmente recomendados

### Aplicação web tldr

https://tldr.inbrowser.app/

### tlrc: cliente oficial em Rust

https://github.com/tldr-pages/tlrc

```bash
x install tlrc
```

```bash
tldr openai
```

### Cliente oficial em Python

```bash
x pipx tldr openai
```

```bash
pip install tldr

tldr openai
```

### Cliente oficial em npm

```bash
x npx tldr openai
```

```bash
npm install -g tldr

tldr openai
```

## Como ver os TLDRs dos módulos do x-cmd nos clientes acima

```bash
x tldr --inject tlrc
```

## Pesquisa na conta oficial do WeChat do oh my x

```bash
tldr
```
