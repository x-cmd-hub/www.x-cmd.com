---
url: /pt-br/mod/umami/site.md
---
# x umami site

Gerenciar e rastrear operações do site

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | Listar todos os sites rastreados |
| [x umami site create](#x-umami-site-create) | Criar um site |
| [x umami site active](#x-umami-site-active) | Obtém o número de usuários ativos em um site |
| [x umami site event](#x-umami-site-event) | Obtém os eventos em um intervalo de tempo específico |
| [x umami site pv](#x-umami-site-pv) | Obtém as visualizações de página em um intervalo de tempo específico |
| [x umami site stats](#x-umami-site-stats) | Obtém estatísticas resumidas do site |
| [x umami site metric](#x-umami-site-metric) | Obtém métricas para um intervalo de tempo específico |
| [x umami site reset](#x-umami-site-reset) | Redefine um site removendo todos os dados relacionados a ele |


### x umami site ls

Listar todos os sites rastreados


- **Exemplo**:

Listar sites (interativo por padrão)

```sh
x umami site ls
```

Listar em CSV

```sh
x umami site ls --csv
```

Listar em TSV

```sh
x umami site ls --tsv
```

Listar em JSON

```sh
x umami site ls --json
```

- **Uso**:

```sh
x umami site ls
```

### x umami site create

Criar um site


- **Exemplo**:

Criar um site

```sh
x umami site create mysite example.com
```

Criar site em uma equipe

```sh
x umami site create mysite example.com --teamId <team-id>
```

Criar site com ID de compartilhamento

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **Uso**:

```sh
x umami site create <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do site no Umami |
| `#2` | O domínio completo do site rastreado |


### x umami site active

Obtém o número de usuários ativos em um site


- **Exemplo**:

Obter usuários ativos de um site (tabela interativa por padrão)

```sh
x umami site active x-cmd
```

Obter usuários ativos (dados brutos)

```sh
x umami site active x-cmd --raw
```

Obter usuários ativos em formato JSON

```sh
x umami site active x-cmd --json
```

Obter usuários ativos por ID do site

```sh
x umami site active .id=abc123
```

- **Uso**:

```sh
x umami site active <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami site event

Obtém os eventos em um intervalo de tempo específico


- **Exemplo**:

Obter eventos do site (tabela interativa por padrão)

```sh
x umami site event x-cmd
```

Obter eventos do site (dados brutos)

```sh
x umami site event x-cmd --raw
```

Obter eventos do site em formato JSON

```sh
x umami site event x-cmd --json
```

Obter eventos por dia

```sh
x umami site event x-cmd --unit day
```

Obter eventos em um intervalo de tempo

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

Obter eventos com fuso horário

```sh
x umami site event x-cmd --timezone America/New_York
```

- **Uso**:

```sh
x umami site event <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami site pv

Obtém as visualizações de página em um intervalo de tempo específico


- **Exemplo**:

Obter visualizações de página (tabela interativa por padrão)

```sh
x umami site pv x-cmd
```

Obter visualizações de página (dados brutos)

```sh
x umami site pv x-cmd --raw
```

Obter visualizações de página em formato JSON

```sh
x umami site pv x-cmd --json
```

Obter visualizações de página por dia

```sh
x umami site pv x-cmd --unit day
```

Obter visualizações de página por mês

```sh
x umami site pv x-cmd --unit month
```

Obter visualizações de página em um intervalo de tempo

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

Obter visualizações de página com fuso horário

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **Uso**:

```sh
x umami site pv <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami site stats

Obtém estatísticas resumidas do site


- **Exemplo**:

Obter estatísticas do site (tabela interativa por padrão)

```sh
x umami site stat x-cmd
```

Obter saída em formato bruto

```sh
x umami site stat x-cmd --raw
```

Obter estatísticas em formato JSON

```sh
x umami site stat x-cmd --json
```

Filtrar estatísticas por país

```sh
x umami site stat x-cmd --country CN
```

Filtrar estatísticas por sistema operacional

```sh
x umami site stat x-cmd --os linux
```

- **Uso**:

```sh
x umami site stats <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami site metric

Obtém métricas para um intervalo de tempo específico


- **Exemplo**:

Obter estatísticas de URL (tabela interativa por padrão)

```sh
x umami site metric x-cmd --type url
```

Obter estatísticas de URL (dados brutos)

```sh
x umami site metric x-cmd --type url --raw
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

Obter estatísticas de eventos

```sh
x umami site metric x-cmd --type event
```

Obter os 10 principais URLs

```sh
x umami site metric x-cmd --type url --limit 10
```

Obter distribuição por país em um intervalo de tempo

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **Uso**:

```sh
x umami site metric <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami site reset

Redefine um site removendo todos os dados relacionados a ele


- **Exemplo**:

Redefinir o site (excluir todos os dados)

```sh
x umami site reset x-cmd
```

Redefinir o site por ID

```sh
x umami site reset .id=abc123
```

- **Uso**:

```sh
x umami site reset <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |
