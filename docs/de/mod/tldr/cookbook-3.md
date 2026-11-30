---
url: /de/mod/tldr/cookbook-3.md
---

# Das tldr-Client-Ökosystem und seine Auswahl

x-cmd liefert mehrere tldr-Betrachter für die Kommandozeile, aber offizielle Clients wie tlrc bieten mehr Vorteile, was Konfigurierbarkeit und die Vielfalt des Ökosystems angeht.

## Offiziell empfohlene tldr-Clients

### tldr-Webanwendung

https://tldr.inbrowser.app/

### tlrc: Offizieller Rust-Client

https://github.com/tldr-pages/tlrc

```bash
x install tlrc
```

```bash
tldr openai
```

### Offizieller Python-Client

```bash
x pipx tldr openai
```

```bash
pip install tldr

tldr openai
```

### Offizieller npm-Client

```bash
x npx tldr openai
```

```bash
npm install -g tldr

tldr openai
```

## So siehst du die TLDRs der x-cmd-Module in den genannten Clients

```bash
x tldr --inject tlrc
```

## Suche im offiziellen WeChat-Account von oh my x

```bash
tldr
```
