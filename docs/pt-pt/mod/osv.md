---
url: /pt-pt/mod/osv.md
---
# x osv

O módulo `osv` é a CLI do projeto OSV (Open Source Vulnerabilities). É usado principalmente para obter informações sobre vulnerabilidades de código aberto e integrar ferramentas de verificação de vulnerabilidades, ajudando programadores e utilizadores a lidar melhor com problemas de segurança do software.

O OSV é um projeto de código aberto iniciado pela Google, com o objetivo de fornecer uma base de dados unificada e facilmente acessível de vulnerabilidades de software livre. O seu site oficial é https://osv.dev.

## Exemplos

Obter as informações de uma vulnerabilidade a partir do seu ID ( osv-*, cve-* etc. sem distinção entre maiúsculas e minúsculas )

```sh
x osv osv-2020-111
```

Usar o osv-scanner para verificar pacotes instalados no sistema ou dependências de projetos locais e gerar um relatório SARIF unificado

```sh
x osv sarif
```

Gerar um relatório SARIF unificado em formato JSON verificando as dependências dos projetos pip no diretório especificado

```sh
x osv sarif pip --json "<project dir>"
```

Consultar as vulnerabilidades da versão especificada do software

```sh
x osv q -p jq -v 1.7.1
```

Consultar as vulnerabilidades do software especificado

```sh
x osv q -p OSS-Fuzz,jq
```

Obter as informações de vulnerabilidade do OSV-2020-111 e mostrá-las em formato JSON.

```sh
x osv vuln --json OSV-2020-111
```

Pesquisar no site osv.dev vulnerabilidades relacionadas com o git.

```sh
x osv : git
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x osv ls](/pt-pt/mod/osv/ls.md) | Listar todos os Cloud Storage |
| [x osv q](/pt-pt/mod/osv/q.md) | Consultar as vulnerabilidades de um pacote e versão especificados |
| [x osv eco](/pt-pt/mod/osv/eco.md) | Listar os ecossistemas suportados pelo OSV |
| [x osv scanner](/pt-pt/mod/osv/scanner.md) | Procurar vulnerabilidades com o osv-scanner |
| [x osv sarif](/pt-pt/mod/osv/sarif.md) | Usar o osv-scanner para verificar pacotes instalados no sistema ou dependências de projetos locais e gerar um relatório SARIF unificado |
| [x osv vuln](/pt-pt/mod/osv/vuln.md) | Obter informações de uma vulnerabilidade a partir do seu ID |
| [x osv ddgo](/pt-pt/mod/osv/ddgo.md) | Pesquisar o conteúdo especificado no site osv.dev |
| [x osv ddgoai](/pt-pt/mod/osv/ddgoai.md) | Pesquisar conteúdo específico no site osv.dev e resumir com IA |
