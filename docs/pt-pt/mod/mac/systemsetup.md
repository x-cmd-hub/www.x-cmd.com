---
url: /pt-pt/mod/mac/systemsetup.md
---
# x mac systemsetup

Definições do Sistema

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | Apresentar o relatório de definições do sistema, incluindo o fuso horário atual, o disco de arranque, o estado do acesso remoto e mais |
| [x mac systemsetup time](#x-mac-systemsetup-time) | Obter ou definir a hora do sistema |
| [x mac systemsetup date](#x-mac-systemsetup-date) | Obter ou definir a data do sistema |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | Obter ou definir o fuso horário atual |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | Obter ou definir o disco de arranque |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | Consultar ou definir propriedades do sistema |


### x mac systemsetup report

Apresentar o relatório de definições do sistema, incluindo o fuso horário atual, o disco de arranque, o estado do acesso remoto e mais


- **Utilização**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

Obter ou definir a hora do sistema


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | Obter a hora do sistema |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | Definir a hora do sistema |


### x mac systemsetup time get

Obter a hora do sistema


- **Utilização**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

Definir a hora do sistema


- **Utilização**:

```sh
x mac systemsetup|ss time set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Hora (hh:mm:ss) |


### x mac systemsetup date

Obter ou definir a data do sistema


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | Obter a data do sistema |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | Definir a data do sistema |


### x mac systemsetup date get

Obter a data do sistema


- **Utilização**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

Definir a data do sistema


- **Utilização**:

```sh
x mac systemsetup|ss date set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Data (mm:dd:yy) |


### x mac systemsetup timezone

Obter ou definir o fuso horário atual


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | Listar os fusos horários suportados pelo sistema |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | Obter o fuso horário usado pelo sistema |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | Definir o fuso horário usado pelo sistema |


### x mac systemsetup timezone ls

Listar os fusos horários suportados pelo sistema


- **Utilização**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

Obter o fuso horário usado pelo sistema


- **Utilização**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

Definir o fuso horário usado pelo sistema


- **Utilização**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Fuso horário |


### x mac systemsetup startupdisk

Obter ou definir o disco de arranque


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | Listar todos os discos de arranque disponíveis |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | Obter o caminho do disco de arranque usado pelo sistema |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | Definir o caminho do disco de arranque usado pelo sistema |


### x mac systemsetup startupdisk ls

Listar todos os discos de arranque disponíveis


- **Utilização**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

Obter o caminho do disco de arranque usado pelo sistema


- **Utilização**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

Definir o caminho do disco de arranque usado pelo sistema


- **Utilização**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do disco de arranque |


### x mac systemsetup attr

Consultar ou definir propriedades do sistema


- **Exemplos**:

Obter o tempo de inatividade do computador antes de entrar no modo de suspensão

```sh
x mac ss attr sleep
```

Definir em 2 minutos o tempo de inatividade antes de o computador entrar no modo de suspensão

```sh
x mac ss attr sleep 2
```

- **Utilização**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Propriedades do Sistema<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | Valores de atributo |
