---
url: /pt-pt/mod/jina/reader.md
---
# x jina reader

Obter dados do site

## Exemplos

Obter o conteúdo do site x-cmd, devolvido no formato Markdown

```sh
x jina reader https://x-cmd.com
```

Obter o conteúdo do site x-cmd, devolvido no formato HTML

```sh
x jina reader --html https://x-cmd.com
```

Obter o conteúdo do site x-cmd sem usar a cache local ou do servidor

```sh
x jina reader --nocache https://x-cmd.com
```

## Utilização

```sh
x jina reader|r [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | URL do site |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--html` | Mostrar os resultados no formato html |
| `--txt` | Mostrar os resultados no formato txt |
| `--md` | Mostrar os resultados no formato markdown |
| `--nocache` | Sem usar a cache local e do servidor |
| `--screenshot` | Mostrar a captura de ecrã |
| `--imagecaption` | Descrever o conteúdo das imagens do site |
