---
url: /pt-pt/mod/osv/sarif.md
---
# x osv sarif

Usar o osv-scanner para verificar pacotes instalados no sistema ou dependências de projetos locais e gerar um relatório SARIF unificado

## Exemplos

Verificar os pacotes instalados com apt e gerar um relatório SARIF unificado

```sh
x osv sarif dpkg
```

Verificar as dependências dos projetos npm no diretório especificado e gerar um relatório SARIF unificado

```sh
x osv sarif npm project/dir/
```

Gerar um relatório SARIF unificado em formato JSON verificando as dependências dos projetos pip no diretório especificado

```sh
x osv sarif pip project/dir/ --json
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | Verifica automaticamente as vulnerabilidades do sistema e dos projetos (atualmente só tem suporte à verificação automática de projetos pip e npm) |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | Verificar pacotes dpkg |
| [x osv sarif apk](#x-osv-sarif-apk) | Verificar pacotes apk |
| [x osv sarif docker](#x-osv-sarif-docker) | Verificar imagens do Docker |
| [x osv sarif pip](#x-osv-sarif-pip) | Verificar projetos pip |
| [x osv sarif npm](#x-osv-sarif-npm) | Verificar projetos npm |


### x osv sarif auto

Verifica automaticamente as vulnerabilidades do sistema e dos projetos (atualmente só tem suporte à verificação automática de projetos pip e npm)


- **Utilização**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

Verificar pacotes dpkg


- **Utilização**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

Verificar pacotes apk


- **Utilização**:

```sh
x osv sarif apk
```

### x osv sarif docker

Verificar imagens do Docker


- **Utilização**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem do Docker |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--all` | Verificar todas as imagens do Docker |


### x osv sarif pip

Verificar projetos pip


- **Utilização**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do projeto |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yml` | Saída em formato YAML |
| `--json` | Saída em formato JSON |
| `--csv` | Saída em formato CSV |


### x osv sarif npm

Verificar projetos npm


- **Utilização**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do projeto |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yml` | Saída em formato YAML |
| `--json` | Saída em formato JSON |
| `--csv` | Saída em formato CSV |
