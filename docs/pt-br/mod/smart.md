---
url: /pt-br/mod/smart.md
---
# x smart

smartctl é uma ferramenta para controlar e monitorar discos, usada para verificar a saúde dos discos, incluindo os dados SMART (Self-Monitoring, Analysis, and Reporting Technology).

Este módulo tem como objetivo ajudar os usuários a usar rapidamente a ferramenta smartctl sem precisar instalá-la e oferece uma forma interativa de listar os dispositivos de disco locais, facilitando a escolha do disco que se deseja verificar.


::: tip O comando smartctl precisa ser executado com privilégios de root para permitir o acesso aos dados SMART do disco.
Se você for um usuário Linux, o módulo sudo será invocado automaticamente para executar o comando, sem necessidade de adicionar o prefixo sudo
:::


## Exemplo

Listar todos os caminhos de disco disponíveis

```sh
x smart --ls
```

Abrir uma interface de usuário interativa para escolher o disco e exibir todas as informações SMART

```sh
x smart
```

exibe no macOS todas as informações SMART do disco /dev/disk0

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

Pesquisar no site smartmontools.com conteúdo relacionado a "disk health" e exibir os resultados da pesquisa em um formato de tabela interativo.

```sh
x smart : disk health
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x smart --app](/pt-br/mod/smart/--app.md) | Exibir interativamente todas as informações SMART do disco |
| [x smart --ls](/pt-br/mod/smart/--ls.md) | Listar os caminhos de disco disponíveis |
| [x smart ddgo](/pt-br/mod/smart/ddgo.md) | Pesquisar informações relevantes no site smartmontools.com usando o DuckDuckGo |
