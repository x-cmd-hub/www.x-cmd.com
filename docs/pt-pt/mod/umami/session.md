---
url: /pt-pt/mod/umami/session.md
---
# x umami session

Operações relacionadas à sessão

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | Obter estatísticas de sessão do site |


### x umami session stat

Obter estatísticas de sessão do site


- **Exemplos**:

Obter estatísticas de sessão (tabela interativa por predefinição)

```sh
x umami session stat x-cmd
```

Obter estatísticas de sessão em formato JSON

```sh
x umami session stat x-cmd --json
```

Obter estatísticas de sessão num intervalo de tempo

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

Filtrar estatísticas de sessão por país

```sh
x umami session stat x-cmd --country CN
```

Filtrar estatísticas de sessão por sistema operativo

```sh
x umami session stat x-cmd --os linux
```

Filtrar estatísticas de sessão por navegador

```sh
x umami session stat x-cmd --browser chrome
```

Filtrar estatísticas de sessão por dispositivo

```sh
x umami session stat x-cmd --device mobile
```

Filtrar estatísticas de sessão por URL

```sh
x umami session stat x-cmd --url /page
```

Filtrar estatísticas de sessão por referenciador

```sh
x umami session stat x-cmd --referrer google.com
```

- **Utilização**:

```sh
x umami session stat <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |
