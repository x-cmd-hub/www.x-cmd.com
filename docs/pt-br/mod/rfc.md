---
url: /pt-br/mod/rfc.md
---
# x rfc

Os documentos RFC cobrem uma ampla gama de protocolos, procedimentos, processos e conceitos da Internet e constituem o principal conjunto de documentos para padrões e práticas da Internet.

## Exemplo

A saída padrão em pipe é TSV — envie diretamente para grep/awk/etc

```sh
x rfc ls
```

Gerar saída CSV para importação no Excel/pandas

```sh
x rfc ls --csv
```

Navegue pelos documentos RFC em uma TUI interativa

```sh
x rfc ls --app
```

Ver o conteúdo do documento RFC 1003

```sh
x rfc txt 1003
```

Pesquisar csv no site da RFC

```sh
x rfc : csv
```

Busca assistida por IA para o protocolo HTTP

```sh
x rfc :: http protocol
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x rfc ls](/pt-br/mod/rfc/ls.md) | Listar todos os documentos RFC |
| [x rfc txt](/pt-br/mod/rfc/txt.md) | Ver a documentação RFC |
| [x rfc ddgo](/pt-br/mod/rfc/ddgo.md) | Pesquisar o conteúdo especificado no site da RFC |
| [x rfc ddgoai](/pt-br/mod/rfc/ddgoai.md) | Pesquisar conteúdo específico no site da RFC e resumi-lo com IA |
