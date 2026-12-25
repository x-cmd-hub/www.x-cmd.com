---
url: /pt-pt/mod/dbnomics/index.md
---
# x dbnomics index

Gerar e consultar o índice local de conjuntos de dados

## Exemplos

Exemplo: descarregar o índice completo de conjuntos de dados do servidor remoto

```sh
x dbnomics index generate
```

Exemplo: listar todos os conjuntos de dados indexados

```sh
x dbnomics index ls
```

Exemplo: pesquisar conjuntos de dados que contenham GDP

```sh
x dbnomics index ls GDP
```

Exemplo: filtrar conjuntos de dados da Eurostat com grep

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## Utilização

```sh
x dbnomics index
```