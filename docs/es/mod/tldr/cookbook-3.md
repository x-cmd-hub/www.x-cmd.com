---
url: /es/mod/tldr/cookbook-3.md
---

# El ecosistema de clientes tldr y qué elegir

x-cmd ofrece varios visores de tldr para la línea de comandos, pero en lo que a configurabilidad y riqueza del ecosistema se refiere, los clientes oficiales como tlrc ofrecen más ventajas.

## Clientes de tldr recomendados oficialmente

### Aplicación web de tldr

https://tldr.inbrowser.app/

### tlrc: cliente oficial en Rust

https://github.com/tldr-pages/tlrc

```bash
x install tlrc
```

```bash
tldr openai
```

### Cliente oficial en Python

```bash
x pipx tldr openai
```

```bash
pip install tldr

tldr openai
```

### Cliente oficial de npm

```bash
x npx tldr openai
```

```bash
npm install -g tldr

tldr openai
```

## Cómo ver los TLDR de los módulos de x-cmd en los clientes anteriores

```bash
x tldr --inject tlrc
```

## Búsqueda en la cuenta oficial de WeChat de oh my x

```bash
tldr
```
