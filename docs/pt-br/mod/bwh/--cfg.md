---
url: /pt-br/mod/bwh/--cfg.md
---
# x bwh --cfg

Gerencie o arquivo de configuração.


::: warning
Após usar o comando x bwh --cfg load para carregar o conteúdo do arquivo relevante, não será possível usar o comando x bwh --cfg cat para ver o conteúdo do arquivo no ambiente de terminal atual.
:::


## Exemplo

Define o valor do item de configuração veid no arquivo de configuração como 1234567 e o valor de apikey como private_XXXXXXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

Obtém o valor de veid no arquivo de perfil chamado X e depois o envia para stdout

```sh
x bwh --cfg get --profile X veid
```

Obtém o valor do campo correspondente no arquivo config yml, depois o atribui à variável correspondente e o envia para stdout

```sh
x bwh --cfg var veid=veid && echo $veid
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | Definir novamente os valores de VEID e API KEY |
| [x bwh --cfg load](#x-bwh-cfg-load) | Carrega as variáveis que especificam o arquivo config yml para gerar os prefixos correspondentes, e usa a config padrão quando está vazio |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | Descarrega as variáveis que especificam o prefixo correspondente gerado pelo arquivo config yml |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | Recarrega as variáveis que especificam o prefixo correspondente gerado pelo arquivo config yml, usando a config padrão quando estão vazias |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | Determina se a variável com o prefixo de variável especificado foi carregada |
| [x bwh --cfg current](#x-bwh-cfg-current) | Exibir as informações do perfil atual |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | Remover o arquivo de configuração |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | Ler e exibir os arquivos de configuração |
| [x bwh --cfg set](#x-bwh-cfg-set) | Define os valores correspondentes ao veid e ao apikey dos itens de configuração no arquivo de configuração |
| [x bwh --cfg get](#x-bwh-cfg-get) | Obtém as informações de configuração do arquivo de configuração |
| [x bwh --cfg var](#x-bwh-cfg-var) | Definir variáveis para arquivos de configuração |


### x bwh --cfg init

Definir novamente os valores de VEID e API KEY


- **Exemplo**:

Definir novamente os valores de VEID e API KEY

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **Uso**:

```sh
x bwh --cfg init <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

Carrega as variáveis que especificam o arquivo config yml para gerar os prefixos correspondentes, e usa a config padrão quando está vazio


- **Exemplo**:

Carrega o arquivo config yml especificado

```sh
x bwh --cfg load <config yml file>
```

- **Uso**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

Descarrega as variáveis que especificam o prefixo correspondente gerado pelo arquivo config yml


- **Exemplo**:

Descarrega o arquivo config yml especificado

```sh
x bwh --cfg unload <config yml file>
```

- **Uso**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

Recarrega as variáveis que especificam o prefixo correspondente gerado pelo arquivo config yml, usando a config padrão quando estão vazias


- **Exemplo**:

Recarrega o arquivo config yml especificado

```sh
x bwh --cfg reload <config yml file>
```

- **Uso**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

Determina se a variável com o prefixo de variável especificado foi carregada


- **Uso**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

Exibir as informações do perfil atual


- **Uso**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

Remover o arquivo de configuração


- **Exemplo**:

Remove as informações do perfil chamado test

```sh
x bwh --cfg rm --profile test
```

- **Uso**:

```sh
x bwh --cfg rm <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

Ler e exibir os arquivos de configuração


- **Exemplo**:

Ler e exibir o conteúdo do arquivo de configuração demo_config.yml

```sh
x bwh --cfg cat --config demo_config.yml
```

- **Uso**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

Define os valores correspondentes ao veid e ao apikey dos itens de configuração no arquivo de configuração


- **Exemplo**:

Define o valor do item de configuração veid no arquivo de configuração como 1234567 e o valor de apikey como private_XXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **Uso**:

```sh
x bwh --cfg set <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

Obtém as informações de configuração do arquivo de configuração


- **Exemplo**:

Obtém o valor do veid cujo nome de perfil é test

```sh
x bwh --cfg get --profile test veid
```

- **Uso**:

```sh
x bwh --cfg get <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

Definir variáveis para arquivos de configuração


- **Exemplo**:

Define o valor da variável de perfil veid como o valor de veid e imprime o valor de veid na saída padrão

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **Uso**:

```sh
x bwh --cfg var <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |
