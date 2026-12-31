---
url: /pt-br/mod/gddy/domain.md
---
# x gddy domain

Gerenciamento de domínios

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | ID do comprador cujos domínios devem ser recuperados |
| [x gddy domain available](#x-gddy-domain-available) | Determinar se o domínio especificado está disponível (são necessários pelo menos 20 domínios na conta para usar esta API) |
| [x gddy domain info](#x-gddy-domain-info) | Recuperar os detalhes do domínio especificado |
| [x gddy domain record](#x-gddy-domain-record) | gerenciamento de registros |


### x gddy domain ls

ID do comprador cujos domínios devem ser recuperados


- **Uso**:

```sh
x gddy domain ls
```

### x gddy domain available

Determinar se o domínio especificado está disponível (são necessários pelo menos 20 domínios na conta para usar esta API)


- **Uso**:

```sh
x gddy domain available <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome de domínio cuja disponibilidade será verificada |


### x gddy domain info

Recuperar os detalhes do domínio especificado


- **Uso**:

```sh
x gddy domain info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome de domínio cujos detalhes serão recuperados |


### x gddy domain record

gerenciamento de registros


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | Adicionar os registros DNS especificados ao domínio especificado |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | Recuperar os registros DNS do domínio especificado com UI interativa |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | Recuperar os registros DNS do domínio especificado como tabela de terminal |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | Editar o domínio especificado com o tipo e o nome especificados |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | Excluir todos os registros DNS do domínio especificado com o tipo e o nome especificados |


### x gddy domain record add

Adicionar os registros DNS especificados ao domínio especificado


- **Uso**:

```sh
x gddy domain record add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Domínio cujos registros DNS serão aumentados |


### x gddy domain record ls

Recuperar os registros DNS do domínio especificado com UI interativa


- **Uso**:

```sh
x gddy domain record ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Domínio cujos registros DNS serão recuperados |


### x gddy domain record ll

Recuperar os registros DNS do domínio especificado como tabela de terminal


- **Uso**:

```sh
x gddy domain record ll <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Domínio cujos registros DNS serão recuperados |


### x gddy domain record edit

Editar o domínio especificado com o tipo e o nome especificados


- **Uso**:

```sh
x gddy domain record edit <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Domínio cujos registros DNS serão editados |


### x gddy domain record rm

Excluir todos os registros DNS do domínio especificado com o tipo e o nome especificados


- **Uso**:

```sh
x gddy domain record rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Domínio cujos registros DNS serão excluídos |
