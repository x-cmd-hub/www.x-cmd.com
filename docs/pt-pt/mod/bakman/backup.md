---
url: /pt-pt/mod/bakman/backup.md
---
# x bakman backup

Criar um backup com marca temporal do(s) ficheiro(s)

## Exemplos

Exemplo: fazer backup de um único ficheiro

```sh
x bakman backup /path/to/config.json
```

Exemplo: fazer backup em lote de vários ficheiros de configuração

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## Utilização

```sh
x bakman backup <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho(s) do(s) ficheiro(s) a incluir no backup (são suportados vários) |
