---
url: /pt-pt/mod/cve/repo.md
---
# x cve repo

Gerir um clone local completo do CVEProject/cvelistV5 (legado)

## Exemplos

Clonar ou obter o CVEProject/cvelistV5 na cache local

```sh
x cve repo update
```

Entrar no clone local do cvelistV5 (cria-o se não existir)

```sh
x cve repo cd
```

Imprimir o JSON em bruto de um único id CVE a partir do clone local

```sh
x cve repo info CVE-2024-0001
```

Imprimir todos os caminhos de ficheiros JSON de CVE no clone local

```sh
x cve repo all
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | Clonar o CVEProject/cvelistV5 na cache local se estiver em falta; caso contrário, executar pull |
| [x cve repo cd](#x-cve-repo-cd) | Garantir que o clone local exista e entrar nele |
| [x cve repo info](#x-cve-repo-info) | Imprimir o JSON em bruto de um único id CVE a partir do clone local |
| [x cve repo all](#x-cve-repo-all) | Listar todos os caminhos de ficheiros JSON de CVE no clone local |


### x cve repo update

Clonar o CVEProject/cvelistV5 na cache local se estiver em falta; caso contrário, executar pull


- **Utilização**:

```sh
x cve repo update
```

### x cve repo cd

Garantir que o clone local exista e entrar nele


- **Utilização**:

```sh
x cve repo cd
```

### x cve repo info

Imprimir o JSON em bruto de um único id CVE a partir do clone local


- **Utilização**:

```sh
x cve repo info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | id de CVE, por exemplo CVE-2024-0001 |


### x cve repo all

Listar todos os caminhos de ficheiros JSON de CVE no clone local


- **Utilização**:

```sh
x cve repo all
```