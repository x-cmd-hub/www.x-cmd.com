---
url: /pt-br/mod/cve/repo.md
---
# x cve repo

Gerenciar um clone local completo do CVEProject/cvelistV5 (legado)

## Exemplo

Clonar ou obter o CVEProject/cvelistV5 no cache local

```sh
x cve repo update
```

Entrar no clone local do cvelistV5 (cria-o se não existir)

```sh
x cve repo cd
```

Imprimir o JSON bruto de um único id CVE a partir do clone local

```sh
x cve repo info CVE-2024-0001
```

Imprimir todos os caminhos de arquivos JSON de CVE no clone local

```sh
x cve repo all
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | Clonar o CVEProject/cvelistV5 no cache local se ausente; caso contrário, executar pull |
| [x cve repo cd](#x-cve-repo-cd) | Garantir que o clone local exista e entrar nele |
| [x cve repo info](#x-cve-repo-info) | Imprimir o JSON bruto de um único id CVE a partir do clone local |
| [x cve repo all](#x-cve-repo-all) | Listar todos os caminhos de arquivos JSON de CVE no clone local |


### x cve repo update

Clonar o CVEProject/cvelistV5 no cache local se ausente; caso contrário, executar pull


- **Uso**:

```sh
x cve repo update
```

### x cve repo cd

Garantir que o clone local exista e entrar nele


- **Uso**:

```sh
x cve repo cd
```

### x cve repo info

Imprimir o JSON bruto de um único id CVE a partir do clone local


- **Uso**:

```sh
x cve repo info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | id de CVE, por exemplo CVE-2024-0001 |


### x cve repo all

Listar todos os caminhos de arquivos JSON de CVE no clone local


- **Uso**:

```sh
x cve repo all
```