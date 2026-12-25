---
url: /pt-pt/mod/bakman/restore.md
---
# x bakman restore

Restaurar um ficheiro a partir do backup

## Exemplos

Exemplo: restaurar a versão mais recente

```sh
x bakman restore /path/to/config.json
```

Exemplo: restaurar uma versão específica

```sh
x bakman restore /path/to/config.json 260319_075050
```

## Utilização

```sh
x bakman restore <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro a restaurar |
| `#2` | Marca temporal da versão do backup (opcional, a mais recente por predefinição) |
