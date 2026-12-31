---
url: /pt-br/mod/bwh/current.md
---
# x bwh current

Exibir ou modificar a configuração atual da VPS.

## Exemplo

Define o VEID para o ambiente atual.  Isso determina em qual VPS os comandos seguintes terão efeito.

```sh
x bwh current set veid=<new_veid>
```

Imprime no console a configuração atual da VPS (caminho da configuração, nome do perfil, VEID, chave de API e configurações de proxy).

```sh
x bwh current print
```

Obtém o caminho do arquivo de configuração atual da VPS e o atribui à variável `x_`.

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

Obtém o VEID da VPS atualmente selecionada.

```sh
x bwh current getor veid
```

Define a chave de API para a VPS atual.

```sh
x bwh current import apikey:=<API KEY>
```

Limpa as variáveis de configuração da VPS atual.

```sh
x bwh current clear
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | Define o valor do campo atual do VPS, armazena-o no ambiente atual como variável e define vários campos de uma só vez |
| [x bwh current ls](#x-bwh-current-ls) | Lista os valores de todos os campos do VPS atual |
| [x bwh current lsi](#x-bwh-current-lsi) | Lista todos os campos do VPS atual e as variáveis de ambiente correspondentes |
| [x bwh current get](#x-bwh-current-get) | Obtém o valor do campo correspondente do VPS atual e escreve-o em stdout |
| [x bwh current get_](#x-bwh-current-get) | Obtém o valor do campo profile correspondente ao VPS atual e atribui o valor à variável especificada `x_` |
| [x bwh current getor](#x-bwh-current-getor) | Obtém o valor do campo correspondente do VPS atual, usa o valor padrão se não existir e escreve-o em stdout |
| [x bwh current print](#x-bwh-current-print) | Exibe as informações do parâmetro especificado do VPS atual |
| [x bwh current import](#x-bwh-current-import) | Obtém o valor do campo correspondente do VPS atual e atribui-o à variável correspondente; você pode atribuir várias variáveis de uma só vez |
| [x bwh current clear](#x-bwh-current-clear) | Limpa o arquivo config yml especificado; se vazio, usa a configuração padrão |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

Define o valor do campo atual do VPS, armazena-o no ambiente atual como variável e define vários campos de uma só vez


- **Uso**:

```sh
x bwh current set
```

### x bwh current ls

Lista os valores de todos os campos do VPS atual


- **Uso**:

```sh
x bwh current ls
```

### x bwh current lsi

Lista todos os campos do VPS atual e as variáveis de ambiente correspondentes


- **Uso**:

```sh
x bwh current lsi
```

### x bwh current get

Obtém o valor do campo correspondente do VPS atual e escreve-o em stdout


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | Exibe o VEID do VPS atual |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | Exibe a API Key do VPS atual |
| [x bwh current get config](#x-bwh-current-get-config) | Exibe o caminho do arquivo de configuração do VPS atual |
| [x bwh current get profile](#x-bwh-current-get-profile) | Exibe o valor do campo profile name do ambiente do VPS atual |


### x bwh current get veid

Exibe o VEID do VPS atual


- **Uso**:

```sh
x bwh current get veid
```

### x bwh current get apikey

Exibe a API Key do VPS atual


- **Uso**:

```sh
x bwh current get apikey
```

### x bwh current get config

Exibe o caminho do arquivo de configuração do VPS atual


- **Uso**:

```sh
x bwh current get config
```

### x bwh current get profile

Exibe o valor do campo profile name do ambiente do VPS atual


- **Uso**:

```sh
x bwh current get profile
```

### x bwh current get_

Obtém o valor do campo profile correspondente ao VPS atual e atribui o valor à variável especificada `x_`


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | Exibe o caminho do arquivo de configuração do VPS atual |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | Exibe o valor do campo profile name do ambiente do VPS atual |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | Exibe o VEID do VPS atual |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | Exibe a API Key do VPS atual |


### x bwh current get_ config

Exibe o caminho do arquivo de configuração do VPS atual


- **Uso**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

Exibe o valor do campo profile name do ambiente do VPS atual


- **Uso**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

Exibe o VEID do VPS atual


- **Uso**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

Exibe a API Key do VPS atual


- **Uso**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

Obtém o valor do campo correspondente do VPS atual, usa o valor padrão se não existir e escreve-o em stdout


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | Obtém o valor do campo VEID do VPS atual e escreve-o em stdout |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | Obtém o valor do campo API Key do VPS atual e escreve-o em stdout |
| [x bwh current getor config](#x-bwh-current-getor-config) | Obtém o caminho do arquivo de configuração do VPS atual e escreve-o em stdout |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | Obtém o valor do campo name do arquivo de configuração do ambiente do VPS atual e escreve-o em stdout |


### x bwh current getor veid

Obtém o valor do campo VEID do VPS atual e escreve-o em stdout


- **Uso**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

Obtém o valor do campo API Key do VPS atual e escreve-o em stdout


- **Uso**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

Obtém o caminho do arquivo de configuração do VPS atual e escreve-o em stdout


- **Uso**:

```sh
x bwh current getor config
```

### x bwh current getor profile

Obtém o valor do campo name do arquivo de configuração do ambiente do VPS atual e escreve-o em stdout


- **Uso**:

```sh
x bwh current getor profile
```

### x bwh current print

Exibe as informações do parâmetro especificado do VPS atual


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | O arquivo de informação de configuração atual do VPS |
| [x bwh current print profile](#x-bwh-current-print-profile) | O perfil do ambiente atual do VPS |
| [x bwh current print veid](#x-bwh-current-print-veid) | Exibe o VEID do VPS atual |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | Exibe a API Key do VPS atual |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | Exibe as informações de proxy do VPS atual |


### x bwh current print config

O arquivo de informação de configuração atual do VPS


- **Uso**:

```sh
x bwh current print config
```

### x bwh current print profile

O perfil do ambiente atual do VPS


- **Uso**:

```sh
x bwh current print profile
```

### x bwh current print veid

Exibe o VEID do VPS atual


- **Uso**:

```sh
x bwh current print veid
```

### x bwh current print apikey

Exibe a API Key do VPS atual


- **Uso**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

Exibe as informações de proxy do VPS atual


- **Uso**:

```sh
x bwh current print proxy
```

### x bwh current import

Obtém o valor do campo correspondente do VPS atual e atribui-o à variável correspondente; você pode atribuir várias variáveis de uma só vez


- **Uso**:

```sh
x bwh current import
```

### x bwh current clear

Limpa o arquivo config yml especificado; se vazio, usa a configuração padrão


- **Uso**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **Uso**:

```sh
x bwh current let
```