---
url: /pt-pt/mod/install/--available-tool.md
---
# x install --available-tool

Consultar os gestores de pacotes disponíveis no ambiente atual

## Exemplos

Listar todos os gestores de pacotes suportados (incluindo os ainda não instalados)

```sh
x install --available-tool
```

Listar apenas os gestores de pacotes instalados

```sh
x install --available-tool --installed
```

## Utilização

```sh
x install --available-tool [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--installed` | Mostrar apenas os gestores de pacotes instalados |
| `--printname` | Imprimir apenas os nomes das ferramentas |
| `--tsv` | Saída no formato TSV |
| `--csv` | Saída no formato CSV |
| `--app` | Mostrar no modo de aplicação interativo |
