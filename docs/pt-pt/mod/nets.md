---
url: /pt-pt/mod/nets.md
---
# x nets

nets é um módulo melhorado concebido para o comando `netstat`, com o objetivo de oferecer uma forma mais intuitiva de apresentar estatísticas de rede.

Tem suporte a modo interativo, vários formatos de saída e capacidades de filtragem flexíveis, simplificando bastante a visualização e a análise do estado da rede.

## Exemplos

Iniciar o modo interativo e selecionar a tabela a visualizar, equivalente a 'x nets view'

```sh
x nets
```

Atualizar os dados de todas as tabelas

```sh
x nets update
```

Ver informações da tabela 'internet' (ligações TCP/UDP)

```sh
x nets view internet
```

Apresentar as informações da tabela 'route' em formato TSV

```sh
x nets view --tsv route
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x nets view](/pt-pt/mod/nets/view.md) | Apresenta informações detalhadas de uma tabela especificada, com seleção interativa ou indicação direta do nome da tabela |
| [x nets update](/pt-pt/mod/nets/update.md) | Atualizar os dados de todas as tabelas |
| [x nets ls](/pt-pt/mod/nets/ls.md) | Listar todas as tabelas disponíveis |
