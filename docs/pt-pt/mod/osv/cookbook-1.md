---
url: /pt-pt/mod/osv/cookbook-1.md
---

# x osv - Ferramenta de consulta e varredura de vulnerabilidades de código aberto

O módulo `x osv` é uma ferramenta de linha de comandos para interagir com o projeto OSV (Open Source Vulnerabilities). O projeto OSV visa oferecer uma base de dados unificada e facilmente acessível de vulnerabilidades de software de código aberto, com o seu site oficial em [https://osv.dev](https://osv.dev). O `x osv` ajuda desenvolvedores e utilizadores a obter facilmente informações de vulnerabilidades de código aberto e integra ferramentas de varredura de vulnerabilidades para lidar melhor com problemas de segurança de software.

::: tip
O OSV é uma base de dados de vulnerabilidades de código aberto que tem suporte a múltiplos ecossistemas, incluindo PyPI, npm, Go etc.
:::

## Consultar informações de vulnerabilidades

O comando `x osv q` é usado para consultar as vulnerabilidades de um pacote e uma versão dados. Tu podes especificar o nome do pacote (`-p` ou `--pkg`), o número da versão (`-v` ou `--version`) ou o hash do commit (`-c` ou `--commit`) para fazer a consulta.

```bash
# Consultar as vulnerabilidades da versão 1.7.1 do jq
x osv q -p jq -v 1.7.1

# Consultar as vulnerabilidades do OSS-Fuzz e do jq
x osv q -p OSS-Fuzz,jq

# Consultar as vulnerabilidades de um commit específico
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Obter detalhes das vulnerabilidades

O comando `x osv vuln` é usado para obter informações detalhadas sobre um ID de vulnerabilidade específico. Tu podes digitar o ID da vulnerabilidade diretamente (ex.: `OSV-2020-111`, sem distinção de maiúsculas) e, opcionalmente, usar os parâmetros `--json` ou `--yml` para especificar o formato de saída.

```bash
# Obter as informações de vulnerabilidade do OSV-2020-111
x osv vuln OSV-2020-111

# Obter as informações de vulnerabilidade do OSV-2020-111 e exibir no formato JSON
x osv vuln --json OSV-2020-111
```

## Listar os ecossistemas compatíveis

O comando `x osv eco` lista todos os ecossistemas compatíveis pelo OSV.

```bash
x osv eco
```

## Varrer vulnerabilidades com o osv-scanner

O comando `x osv scanner` usa a ferramenta `osv-scanner` para varrer vários meios (como diretórios de projeto, ficheiros etc.) à procura de dependências e comparar os resultados com a base de dados do OSV.

```bash
# Varrer as dependências do diretório do projeto
x osv scanner project/dir/

# Varrer ficheiros específicos (ex.: requirements.txt, package-lock.json)
x osv scanner --lockfile requirements.txt
```

::: info
O comando `x osv scanner fix` (recurso experimental) varre manifests e/ou lockfiles à procura de vulnerabilidades e sugere correções
:::

## Gerar relatórios SARIF

O comando `x osv sarif` usa o `osv-scanner` para varrer pacotes instalados no sistema ou dependências de projetos locais e gerar relatórios unificados no formato SARIF (Static Analysis Results Interchange Format). Tu podes escolher varrer diferentes gestores de pacotes (ex.: `dpkg`, `apk`, `pip`, `npm`, `docker`) e especificar os formatos de saída (ex.: `--json`, `--yml`, `--csv`).

```bash
# Varrer os pacotes do dpkg e gerar o relatório SARIF
x osv sarif dpkg

# Varrer as dependências de um projeto npm no diretório especificado e gerar o relatório SARIF no formato JSON
x osv sarif npm project/dir/ --json

# Varrer as dependências de um projeto pip no diretório especificado e gerar o relatório SARIF
x osv sarif pip project/dir/
```

::: tip
O comando `x osv sarif auto` (recurso experimental) varre automaticamente as vulnerabilidades do sistema e do projeto (hoje só tem suporte à varredura automática de projetos pip e npm)
:::

## Procurar no site osv.dev

O comando `x osv :` (usando `:` como prefixo) procura o conteúdo especificado no site osv.dev. O comando `x osv ::` (usando `::` como prefixo) procura o conteúdo especificado no site osv.dev e usa IA para resumir.

```bash
# Procurar no site osv.dev as vulnerabilidades relacionadas a "git"
x osv : git

# Procurar por "git" no site osv.dev e usar IA para resumir
x osv :: git
```

## Resumo

O `x osv` oferece um conjunto completo de ferramentas para consultar, varrer e analisar vulnerabilidades de software de código aberto. Combinando diferentes comandos e parâmetros, tu podes gerir e resolver problemas de segurança nos teus projetos com eficiência. Visita [https://x-cmd.com](https://x-cmd.com) para mais informações.
