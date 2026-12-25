---
url: /pt-pt/mod/bwh/current.md
---
# x bwh current

Mostrar ou modificar a configuração atual do VPS.

## Exemplos

Define o VEID para o ambiente atual.  Isto determina em que VPS os comandos seguintes terão efeito.

```sh
x bwh current set veid=<new_veid>
```

Imprime na consola a configuração atual do VPS (caminho da configuração, nome do perfil, VEID, chave de API e configurações de proxy).

```sh
x bwh current print
```

Obtém o caminho do ficheiro de configuração atual do VPS e atribui-o à variável `x_`.

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

Obtém o VEID do VPS atualmente selecionado.

```sh
x bwh current getor veid
```

Define a chave de API do VPS atual.

```sh
x bwh current import apikey:=<API KEY>
```

Limpa as variáveis de configuração do VPS atual.

```sh
x bwh current clear
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | Define o valor do campo atual do VPS, armazena-o no ambiente atual como variável e define vários campos de uma só vez |
| [x bwh current ls](#x-bwh-current-ls) | Lista os valores de todos os campos do VPS atual |
| [x bwh current lsi](#x-bwh-current-lsi) | Lista todos os campos do VPS atual e as variáveis de ambiente correspondentes |
| [x bwh current get](#x-bwh-current-get) | Obtém o valor do campo correspondente do VPS atual e escreve-o em stdout |
| [x bwh current get_](#x-bwh-current-get) | Obtém o valor do campo profile correspondente ao VPS atual e atribui o valor à variável especificada `x_` |
| [x bwh current getor](#x-bwh-current-getor) | Obtém o valor do campo correspondente do VPS atual, usa o valor predefinido se não existir e escreve-o em stdout |
| [x bwh current print](#x-bwh-current-print) | Mostra as informações do parâmetro especificado do VPS atual |
| [x bwh current import](#x-bwh-current-import) | Obtém o valor do campo correspondente do VPS atual e atribui-o à variável correspondente; podes atribuir várias variáveis de uma só vez |
| [x bwh current clear](#x-bwh-current-clear) | Limpa o ficheiro config yml especificado; se estiver vazio, usa a configuração predefinida |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

Define o valor do campo atual do VPS, armazena-o no ambiente atual como variável e define vários campos de uma só vez


- **Utilização**:

```sh
x bwh current set
```

### x bwh current ls

Lista os valores de todos os campos do VPS atual


- **Utilização**:

```sh
x bwh current ls
```

### x bwh current lsi

Lista todos os campos do VPS atual e as variáveis de ambiente correspondentes


- **Utilização**:

```sh
x bwh current lsi
```

### x bwh current get

Obtém o valor do campo correspondente do VPS atual e escreve-o em stdout


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | Mostra o VEID do VPS atual |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | Mostra a API Key do VPS atual |
| [x bwh current get config](#x-bwh-current-get-config) | Mostra o caminho do ficheiro de configuração do VPS atual |
| [x bwh current get profile](#x-bwh-current-get-profile) | Mostra o valor do campo profile name do ambiente do VPS atual |


### x bwh current get veid

Mostra o VEID do VPS atual


- **Utilização**:

```sh
x bwh current get veid
```

### x bwh current get apikey

Mostra a API Key do VPS atual


- **Utilização**:

```sh
x bwh current get apikey
```

### x bwh current get config

Mostra o caminho do ficheiro de configuração do VPS atual


- **Utilização**:

```sh
x bwh current get config
```

### x bwh current get profile

Mostra o valor do campo profile name do ambiente do VPS atual


- **Utilização**:

```sh
x bwh current get profile
```

### x bwh current get_

Obtém o valor do campo profile correspondente ao VPS atual e atribui o valor à variável especificada `x_`


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | Mostra o caminho do ficheiro de configuração do VPS atual |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | Mostra o valor do campo profile name do ambiente do VPS atual |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | Mostra o VEID do VPS atual |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | Mostra a API Key do VPS atual |


### x bwh current get_ config

Mostra o caminho do ficheiro de configuração do VPS atual


- **Utilização**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

Mostra o valor do campo profile name do ambiente do VPS atual


- **Utilização**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

Mostra o VEID do VPS atual


- **Utilização**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

Mostra a API Key do VPS atual


- **Utilização**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

Obtém o valor do campo correspondente do VPS atual, usa o valor predefinido se não existir e escreve-o em stdout


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | Obtém o valor do campo VEID do VPS atual e escreve-o em stdout |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | Obtém o valor do campo API Key do VPS atual e escreve-o em stdout |
| [x bwh current getor config](#x-bwh-current-getor-config) | Obtém o caminho do ficheiro de configuração do VPS atual e escreve-o em stdout |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | Obtém o valor do campo name do ficheiro de configuração do ambiente do VPS atual e escreve-o em stdout |


### x bwh current getor veid

Obtém o valor do campo VEID do VPS atual e escreve-o em stdout


- **Utilização**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

Obtém o valor do campo API Key do VPS atual e escreve-o em stdout


- **Utilização**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

Obtém o caminho do ficheiro de configuração do VPS atual e escreve-o em stdout


- **Utilização**:

```sh
x bwh current getor config
```

### x bwh current getor profile

Obtém o valor do campo name do ficheiro de configuração do ambiente do VPS atual e escreve-o em stdout


- **Utilização**:

```sh
x bwh current getor profile
```

### x bwh current print

Mostra as informações do parâmetro especificado do VPS atual


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | O ficheiro de informação de configuração atual do VPS |
| [x bwh current print profile](#x-bwh-current-print-profile) | O perfil do ambiente atual do VPS |
| [x bwh current print veid](#x-bwh-current-print-veid) | Mostra o VEID do VPS atual |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | Mostra a API Key do VPS atual |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | Mostra as informações de proxy do VPS atual |


### x bwh current print config

O ficheiro de informação de configuração atual do VPS


- **Utilização**:

```sh
x bwh current print config
```

### x bwh current print profile

O perfil do ambiente atual do VPS


- **Utilização**:

```sh
x bwh current print profile
```

### x bwh current print veid

Mostra o VEID do VPS atual


- **Utilização**:

```sh
x bwh current print veid
```

### x bwh current print apikey

Mostra a API Key do VPS atual


- **Utilização**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

Mostra as informações de proxy do VPS atual


- **Utilização**:

```sh
x bwh current print proxy
```

### x bwh current import

Obtém o valor do campo correspondente do VPS atual e atribui-o à variável correspondente; podes atribuir várias variáveis de uma só vez


- **Utilização**:

```sh
x bwh current import
```

### x bwh current clear

Limpa o ficheiro config yml especificado; se estiver vazio, usa a configuração predefinida


- **Utilização**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **Utilização**:

```sh
x bwh current let
```