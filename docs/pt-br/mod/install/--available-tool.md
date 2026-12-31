---
url: /pt-br/mod/install/--available-tool.md
---
# x install --available-tool

Consultar os gerenciadores de pacotes disponíveis no ambiente atual

## Exemplo

Listar todos os gerenciadores de pacotes suportados (inclusive os ainda não instalados)

```sh
x install --available-tool
```

Listar apenas os gerenciadores de pacotes instalados

```sh
x install --available-tool --installed
```

## Uso

```sh
x install --available-tool [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--installed` | Mostrar apenas os gerenciadores de pacotes instalados |
| `--printname` | Imprimir apenas os nomes das ferramentas |
| `--tsv` | Saída no formato TSV |
| `--csv` | Saída no formato CSV |
| `--app` | Exibir no modo de aplicativo interativo |
