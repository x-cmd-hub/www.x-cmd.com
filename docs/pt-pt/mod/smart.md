---
url: /pt-pt/mod/smart.md
---
# x smart

O smartctl é uma ferramenta para controlar e monitorizar discos, usada para verificar o estado de saúde dos discos, incluindo os dados SMART (Self-Monitoring, Analysis, and Reporting Technology).

Este módulo tem como objetivo ajudar os utilizadores a usar rapidamente a ferramenta smartctl sem precisarem de a instalar e oferece uma forma interativa de listar os dispositivos de disco locais, facilitando a escolha do disco que se pretende verificar.


::: tip O comando smartctl precisa de ser executado com privilégios de root para permitir o acesso aos dados SMART do disco.
Se fores um utilizador Linux, o módulo sudo será invocado automaticamente para executar o comando, sem necessidade de adicionar o prefixo sudo
:::


## Exemplos

Listar todos os caminhos de disco disponíveis

```sh
x smart --ls
```

Abrir uma interface de utilizador interativa para escolher o disco e apresentar todas as informações SMART

```sh
x smart
```

apresenta no macOS todas as informações SMART do disco /dev/disk0

```sh
x smart -a /dev/disk0
```

Gerar um relatório com o Gemini com base nas informações SMART do disco

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

Abrir uma sessão interativa do Gemini para discutir as informações SMART do disco

```sh
x smart -a /dev/disk0 | @gemini
```

Pesquisar no site smartmontools.com conteúdo relacionado com "disk health" e apresentar os resultados da pesquisa num formato de tabela interativo.

```sh
x smart : disk health
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x smart --app](/pt-pt/mod/smart/--app.md) | Apresentar interativamente todas as informações SMART do disco |
| [x smart --ls](/pt-pt/mod/smart/--ls.md) | Listar os caminhos de disco disponíveis |
| [x smart ddgo](/pt-pt/mod/smart/ddgo.md) | Pesquisar informações relevantes no site smartmontools.com usando o DuckDuckGo |
