---
url: /pt-br/mod/umami.md
---
# x umami

CLI do umami


::: tip Obter o token de acesso do Umami Cloud: https://umami.is/docs/cloud/api-key
- No ambiente interativo use `x umami init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x umami --cfg token=<token>` para adicionar o token de acesso.
- Endpoint da API V2: https://api.umami.is (nuvem) ou http://&lt;self-hosted&gt;/api (auto-hospedado v2)
:::


## Exemplo

Listar todos os sites (tabela interativa por padrão)

```sh
x umami site ls
```

Listar sites em formato CSV

```sh
x umami site ls --csv
```

Listar sites em formato TSV

```sh
x umami site ls --tsv
```

Listar sites em formato JSON

```sh
x umami site ls --json
```

Listar sites em formato YAML

```sh
x umami site ls --yml
```

Criar um site

```sh
x umami site create mysite example.com
```

Obter estatísticas do site

```sh
x umami site stat x-cmd
```

Obter estatísticas do site em JSON

```sh
x umami site stat x-cmd --json
```

Obter visualizações de página

```sh
x umami site pv x-cmd
```

Obter visualizações de página por dia

```sh
x umami site pv x-cmd --unit day
```

Obter usuários ativos agora

```sh
x umami site active x-cmd
```

Obter estatísticas de URL

```sh
x umami site metric x-cmd --type url
```

Obter distribuição por país

```sh
x umami site metric x-cmd --type country
```

Obter estatísticas do navegador

```sh
x umami site metric x-cmd --type browser
```

Obter estatísticas do sistema operacional

```sh
x umami site metric x-cmd --type os
```

Obter estatísticas do dispositivo

```sh
x umami site metric x-cmd --type device
```

Obter estatísticas de referenciadores

```sh
x umami site metric x-cmd --type referrer
```

Obter eventos do site

```sh
x umami site event x-cmd
```

Redefinir o site (excluir todos os dados)

```sh
x umami site reset x-cmd
```

Obter dados de eventos

```sh
x umami event ls x-cmd
```

Obter estatísticas de campos de eventos

```sh
x umami event field x-cmd
```

Obter resumo das estatísticas de eventos

```sh
x umami event stat x-cmd
```

Obter estatísticas de sessão

```sh
x umami session stat x-cmd
```

Obter informações do usuário atual

```sh
x umami me ls --me
```

Obter as equipes do usuário

```sh
x umami me ls --teams
```

Obter os sites do usuário

```sh
x umami me ls --websites
```

Configurar o token e o endpoint

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

Exibir a configuração atual

```sh
x umami --cur
```

Configuração interativa

```sh
x umami init
```

Criar site em uma equipe

```sh
x umami site create mysite example.com --teamId <team-id>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x umami cfg](/pt-br/mod/umami/cfg.md) | Gerenciar a configuração do módulo umami |
| [x umami cur](/pt-br/mod/umami/cur.md) | Configuração do módulo Umami para gerenciar a sessão atual |
| [x umami init](/pt-br/mod/umami/init.md) | Inicializar a configuração usando um formulário interativo |
| [x umami site](/pt-br/mod/umami/site.md) | Gerenciar e rastrear operações do site |
| [x umami event](/pt-br/mod/umami/event.md) | Obter dados de eventos |
| [x umami me](/pt-br/mod/umami/me.md) | Obter informações do usuário atual, equipes e sites |
| [x umami session](/pt-br/mod/umami/session.md) | Operações relacionadas à sessão |
