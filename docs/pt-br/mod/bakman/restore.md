---
url: /pt-br/mod/bakman/restore.md
---
# x bakman restore

Restaurar arquivo a partir do backup

## Exemplo

Exemplo: restaurar a versão mais recente

```sh
x bakman restore /path/to/config.json
```

Exemplo: restaurar uma versão específica

```sh
x bakman restore /path/to/config.json 260319_075050
```

## Uso

```sh
x bakman restore <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo a restaurar |
| `#2` | Carimbo de data/hora da versão do backup (opcional, o mais recente por padrão) |
