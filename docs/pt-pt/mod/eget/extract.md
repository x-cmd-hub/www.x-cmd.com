---
url: /pt-pt/mod/eget/extract.md
---
# x eget extract

Extrair o binário de um arquivo local

## Exemplos

Extrair para o diretório atual

```sh
x eget extract ./rg-14.1.0.tar.gz
```

Extrair para um diretório específico

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

Extrair um ficheiro específico por glob de nome

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

Extrair todo o conteúdo do arquivo

```sh
x eget extract --all ./archive.tar.gz
```

## Utilização

```sh
x eget extract
```