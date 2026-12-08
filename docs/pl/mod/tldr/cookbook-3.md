---
url: /pl/mod/tldr/cookbook-3.md
---

# Ekosystem klientów tldr i wybór

x-cmd udostępnia kilka przeglądark tldr działających w wierszu poleceń, ale ze względu na konfigurowalność i bogactwo ekosystemu oficjalne klienty, takie jak tlrc, mają więcej zalet.

## Oficjalnie zalecane klienty tldr

### Aplikacja webowa tldr

https://tldr.inbrowser.app/

### tlrc: oficjalny klient w Rust

https://github.com/tldr-pages/tlrc

```bash
x install tlrc
```

```bash
tldr openai
```

### Oficjalny klient w Pythonie

```bash
x pipx tldr openai
```

```bash
pip install tldr

tldr openai
```

### Oficjalny klient npm

```bash
x npx tldr openai
```

```bash
npm install -g tldr

tldr openai
```

## Jak oglądać TLDR-y modułów x-cmd w powyższych klientach

```bash
x tldr --inject tlrc
```

## Wyszukiwanie w oficjalnym koncie WeChat oh my x

```bash
tldr
```
