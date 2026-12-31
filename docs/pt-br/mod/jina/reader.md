---
url: /pt-br/mod/jina/reader.md
---
# x jina reader

Obter dados do site

## Exemplo

Recuperar o conteúdo do site x-cmd, retornado no formato Markdown

```sh
x jina reader https://x-cmd.com
```

Recuperar o conteúdo do site x-cmd, retornado no formato HTML

```sh
x jina reader --html https://x-cmd.com
```

Recuperar o conteúdo do site x-cmd sem usar o cache local ou do servidor

```sh
x jina reader --nocache https://x-cmd.com
```

## Uso

```sh
x jina reader|r [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | URL do site |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--html` | Exibir os resultados no formato html |
| `--txt` | Exibir os resultados no formato txt |
| `--md` | Exibir os resultados no formato markdown |
| `--nocache` | Sem usar o cache local e do servidor |
| `--screenshot` | Exibir a captura de tela |
| `--imagecaption` | Descrever o conteúdo das imagens do site |
