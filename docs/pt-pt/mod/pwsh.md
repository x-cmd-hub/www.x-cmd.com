---
url: /pt-pt/mod/pwsh.md
---
# x pwsh

Invocar o PowerShell a partir de terminais WSL2 ou Git Bash, fornecendo funcionalidades completas de gestão do Windows, incluindo gestão do sistema, processos e discos

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | Entrar no modo interativo do PowerShell |
| [x pwsh computer](#x-pwsh-computer) | Alterar o estado do computador |
| [x pwsh disk](#x-pwsh-disk) | Gestão de discos |
| [x pwsh ip](#x-pwsh-ip) | Gestão de endereços IP |
| [x pwsh log](#x-pwsh-log) | Gestão de logs do sistema |
| [x pwsh perf](#x-pwsh-perf) | Gestão de desempenho |
| [x pwsh part](#x-pwsh-part) | Gestão de partições de disco |
| [x pwsh path](#x-pwsh-path) | Gestão de caminhos do sistema |
| [x pwsh ps](#x-pwsh-ps) | Gestão de processos do sistema |
| [x pwsh service](#x-pwsh-service) | Gestão de serviços em segundo plano do sistema |
| [x pwsh kill](#x-pwsh-kill) | Parar um ou mais processos em execução |
| [x pwsh lsof](#x-pwsh-lsof) | Obter as informações do computador |
| [x pwsh admin](#x-pwsh-admin) | Usar a identidade de administrador |
| [x pwsh setup](#x-pwsh-setup) | Injetar x-cmd no ambiente PowerShell, só pode ser usado no ambiente Git Bash |


### x pwsh --repl

Entrar no modo interativo do PowerShell


- **Utilização**:

```sh
x pwsh --repl
```

### x pwsh computer

Alterar o estado do computador


- **Utilização**:

```sh
x pwsh computer
```

### x pwsh disk

Gestão de discos


- **Utilização**:

```sh
x pwsh disk
```

### x pwsh ip

Gestão de endereços IP


- **Utilização**:

```sh
x pwsh ip [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-c`, `--csv` | Apresentar informações de dados de endereços IP no formato de dados CSV |
| `-j`, `--json` | Apresentar informações de dados de endereços IP no formato de dados JSON |
| `-l`, `--list` | Apresentar informações de dados de endereços IP em formato de lista |


### x pwsh log

Gestão de logs do sistema


- **Utilização**:

```sh
x pwsh log
```

### x pwsh perf

Gestão de desempenho


- **Utilização**:

```sh
x pwsh perf
```

### x pwsh part

Gestão de partições de disco


- **Utilização**:

```sh
x pwsh part
```

### x pwsh path

Gestão de caminhos do sistema


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | Importar informações de caminho do subsistema WSL2 |
| [x pwsh path ls](#x-pwsh-path-ls) | Listar informações de dados de partições de disco |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | Obter o caminho de bash.exe do Git Bash |


### x pwsh path import

Importar informações de caminho do subsistema WSL2


- **Utilização**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

Listar informações de dados de partições de disco


- **Utilização**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

Obter o caminho de bash.exe do Git Bash


- **Utilização**:

```sh
x pwsh path gitbash [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--unix` | Apresentar o caminho no estilo Unix |
| `--windows` | Apresentar o caminho no estilo Windows (por defeito) |


### x pwsh ps

Gestão de processos do sistema


- **Utilização**:

```sh
x pwsh ps
```

### x pwsh service

Gestão de serviços em segundo plano do sistema


- **Utilização**:

```sh
x pwsh service
```

### x pwsh kill

Parar um ou mais processos em execução


- **Utilização**:

```sh
x pwsh kill
```

### x pwsh lsof

Obter as informações do computador


- **Utilização**:

```sh
x pwsh lsof
```

### x pwsh admin

Usar a identidade de administrador


- **Utilização**:

```sh
x pwsh admin
```

### x pwsh setup

Injetar x-cmd no ambiente PowerShell, só pode ser usado no ambiente Git Bash


- **Utilização**:

```sh
x pwsh setup|--setup
```