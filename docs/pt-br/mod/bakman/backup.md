---
url: /pt-br/mod/bakman/backup.md
---
# x bakman backup

Criar backup com carimbo de data/hora do(s) arquivo(s)

## Exemplo

Exemplo: fazer backup de um único arquivo

```sh
x bakman backup /path/to/config.json
```

Exemplo: fazer backup em lote de vários arquivos de configuração

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## Uso

```sh
x bakman backup <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho(s) do(s) arquivo(s) a fazer backup (vários suportados) |
