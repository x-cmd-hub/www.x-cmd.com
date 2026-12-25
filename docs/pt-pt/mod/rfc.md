---
url: /pt-pt/mod/rfc.md
---
# x rfc

Os documentos RFC abrangem uma ampla gama de protocolos, procedimentos, processos e conceitos da Internet e constituem o principal conjunto de documentos para normas e práticas da Internet.

## Exemplos

A saída predefinida em pipe é TSV — envia diretamente para grep/awk/etc

```sh
x rfc ls
```

Gerar saída CSV para importação no Excel/pandas

```sh
x rfc ls --csv
```

Navega pelos documentos RFC numa TUI interativa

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

Pesquisa assistida por IA sobre o protocolo HTTP

```sh
x rfc :: http protocol
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x rfc ls](/pt-pt/mod/rfc/ls.md) | Listar todos os documentos RFC |
| [x rfc txt](/pt-pt/mod/rfc/txt.md) | Ver a documentação RFC |
| [x rfc ddgo](/pt-pt/mod/rfc/ddgo.md) | Pesquisar o conteúdo especificado no site da RFC |
| [x rfc ddgoai](/pt-pt/mod/rfc/ddgoai.md) | Pesquisar conteúdo específico no site da RFC e resumi-lo com IA |
