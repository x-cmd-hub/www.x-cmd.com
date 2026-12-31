---
url: /pt-br/mod/pwsh.md
---
# x pwsh

Invocar o PowerShell a partir de terminais WSL2 ou Git Bash, fornecendo recursos completos de gerenciamento do Windows, incluindo gerenciamento de sistema, processos e discos

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | Entrar no modo interativo do PowerShell |
| [x pwsh computer](#x-pwsh-computer) | Alterar o estado do computador |
| [x pwsh disk](#x-pwsh-disk) | Gerenciamento de discos |
| [x pwsh ip](#x-pwsh-ip) | Gerenciamento de endereços IP |
| [x pwsh log](#x-pwsh-log) | Gerenciamento de logs do sistema |
| [x pwsh perf](#x-pwsh-perf) | Gerenciamento de desempenho |
| [x pwsh part](#x-pwsh-part) | Gerenciamento de partições de disco |
| [x pwsh path](#x-pwsh-path) | Gerenciamento de caminhos do sistema |
| [x pwsh ps](#x-pwsh-ps) | Gerenciamento de processos do sistema |
| [x pwsh service](#x-pwsh-service) | Gerenciamento de serviços em segundo plano do sistema |
| [x pwsh kill](#x-pwsh-kill) | Parar um ou mais processos em execução |
| [x pwsh lsof](#x-pwsh-lsof) | Obter as informações do computador |
| [x pwsh admin](#x-pwsh-admin) | Usar a identidade de administrador |
| [x pwsh setup](#x-pwsh-setup) | Injetar x-cmd no ambiente PowerShell, só pode ser usado no ambiente Git Bash |


### x pwsh --repl

Entrar no modo interativo do PowerShell


- **Uso**:

```sh
x pwsh --repl
```

### x pwsh computer

Alterar o estado do computador


- **Uso**:

```sh
x pwsh computer
```

### x pwsh disk

Gerenciamento de discos


- **Uso**:

```sh
x pwsh disk
```

### x pwsh ip

Gerenciamento de endereços IP


- **Uso**:

```sh
x pwsh ip [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-c`, `--csv` | Exibir informações de dados de endereços IP no formato de dados CSV |
| `-j`, `--json` | Exibir informações de dados de endereços IP no formato de dados JSON |
| `-l`, `--list` | Exibir informações de dados de endereços IP em formato de lista |


### x pwsh log

Gerenciamento de logs do sistema


- **Uso**:

```sh
x pwsh log
```

### x pwsh perf

Gerenciamento de desempenho


- **Uso**:

```sh
x pwsh perf
```

### x pwsh part

Gerenciamento de partições de disco


- **Uso**:

```sh
x pwsh part
```

### x pwsh path

Gerenciamento de caminhos do sistema


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | Importar informações de caminho do subsistema WSL2 |
| [x pwsh path ls](#x-pwsh-path-ls) | Listar informações de dados de partições de disco |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | Obter o caminho de bash.exe do Git Bash |


### x pwsh path import

Importar informações de caminho do subsistema WSL2


- **Uso**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

Listar informações de dados de partições de disco


- **Uso**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

Obter o caminho de bash.exe do Git Bash


- **Uso**:

```sh
x pwsh path gitbash [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--unix` | Exibir o caminho no estilo Unix |
| `--windows` | Exibir o caminho no estilo Windows (padrão) |


### x pwsh ps

Gerenciamento de processos do sistema


- **Uso**:

```sh
x pwsh ps
```

### x pwsh service

Gerenciamento de serviços em segundo plano do sistema


- **Uso**:

```sh
x pwsh service
```

### x pwsh kill

Parar um ou mais processos em execução


- **Uso**:

```sh
x pwsh kill
```

### x pwsh lsof

Obter as informações do computador


- **Uso**:

```sh
x pwsh lsof
```

### x pwsh admin

Usar a identidade de administrador


- **Uso**:

```sh
x pwsh admin
```

### x pwsh setup

Injetar x-cmd no ambiente PowerShell, só pode ser usado no ambiente Git Bash


- **Uso**:

```sh
x pwsh setup|--setup
```