---
url: /mod/tldr/cookbook-3.md
---

# tldr Client Ecosystem and Choices

x-cmd provides several command-line tldr viewers, but for configurability and ecosystem richness, official clients like tlrc offer more advantages.

## Officially Recommended tldr Clients

### tldr Web Application

https://tldr.inbrowser.app/

### tlrc: Rust Official Client

https://github.com/tldr-pages/tlrc

```bash
x install tlrc
```

```bash
tldr openai
```

### Python Official Client

```bash
x pipx tldr openai
```

```bash
pip install tldr

tldr openai
```

### npm Official Client

```bash
x npx tldr openai
```

```bash
npm install -g tldr

tldr openai
```

## How to View x-cmd Module TLDRs in the Above Clients

```bash
x tldr --inject tlrc
```

## oh my x WeChat Official Account Search

```bash
tldr
```
