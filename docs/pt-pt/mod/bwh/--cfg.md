---
url: /pt-pt/mod/bwh/--cfg.md
---
# x bwh --cfg

Gere o ficheiro de configuração.


::: warning
Depois de usares o comando x bwh --cfg load para carregar o conteúdo do ficheiro relevante, não será possível usar o comando x bwh --cfg cat para ver o conteúdo do ficheiro no ambiente de terminal atual.
:::


## Exemplos

Define o valor do item de configuração veid no ficheiro de configuração como 1234567 e o valor de apikey como private_XXXXXXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

Obtém o valor de veid no ficheiro de perfil chamado X e depois envia-o para stdout

```sh
x bwh --cfg get --profile X veid
```

Obtém o valor do campo correspondente no ficheiro config yml, depois atribui-o à variável correspondente e envia-o para stdout

```sh
x bwh --cfg var veid=veid && echo $veid
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | Definir novamente os valores de VEID e API KEY |
| [x bwh --cfg load](#x-bwh-cfg-load) | Carrega as variáveis que especificam o ficheiro config yml para gerar os prefixos correspondentes, e usa a config predefinida quando está vazio |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | Descarrega da memória as variáveis que especificam o prefixo correspondente gerado pelo ficheiro config yml |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | Recarrega as variáveis que especificam o prefixo correspondente gerado pelo ficheiro config yml, usando a config predefinida quando estão vazias |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | Determina se a variável com o prefixo de variável especificado foi carregada |
| [x bwh --cfg current](#x-bwh-cfg-current) | Mostrar as informações do perfil atual |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | Remover o ficheiro de configuração |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | Ler e mostrar os ficheiros de configuração |
| [x bwh --cfg set](#x-bwh-cfg-set) | Define os valores correspondentes ao veid e à apikey dos itens de configuração no ficheiro de configuração |
| [x bwh --cfg get](#x-bwh-cfg-get) | Obtém as informações de configuração do ficheiro de configuração |
| [x bwh --cfg var](#x-bwh-cfg-var) | Definir variáveis para ficheiros de configuração |


### x bwh --cfg init

Definir novamente os valores de VEID e API KEY


- **Exemplos**:

Definir novamente os valores de VEID e API KEY

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **Utilização**:

```sh
x bwh --cfg init <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

Carrega as variáveis que especificam o ficheiro config yml para gerar os prefixos correspondentes, e usa a config predefinida quando está vazio


- **Exemplos**:

Carrega o ficheiro config yml especificado

```sh
x bwh --cfg load <config yml file>
```

- **Utilização**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

Descarrega da memória as variáveis que especificam o prefixo correspondente gerado pelo ficheiro config yml


- **Exemplos**:

Descarrega da memória o ficheiro config yml especificado

```sh
x bwh --cfg unload <config yml file>
```

- **Utilização**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

Recarrega as variáveis que especificam o prefixo correspondente gerado pelo ficheiro config yml, usando a config predefinida quando estão vazias


- **Exemplos**:

Recarrega o ficheiro config yml especificado

```sh
x bwh --cfg reload <config yml file>
```

- **Utilização**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

Determina se a variável com o prefixo de variável especificado foi carregada


- **Utilização**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

Mostrar as informações do perfil atual


- **Utilização**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

Remover o ficheiro de configuração


- **Exemplos**:

Remove as informações do perfil chamado test

```sh
x bwh --cfg rm --profile test
```

- **Utilização**:

```sh
x bwh --cfg rm <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

Ler e mostrar os ficheiros de configuração


- **Exemplos**:

Ler e mostrar o conteúdo do ficheiro de configuração demo_config.yml

```sh
x bwh --cfg cat --config demo_config.yml
```

- **Utilização**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

Define os valores correspondentes ao veid e à apikey dos itens de configuração no ficheiro de configuração


- **Exemplos**:

Define o valor do item de configuração veid no ficheiro de configuração como 1234567 e o valor de apikey como private_XXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **Utilização**:

```sh
x bwh --cfg set <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

Obtém as informações de configuração do ficheiro de configuração


- **Exemplos**:

Obtém o valor do veid cujo nome de perfil é test

```sh
x bwh --cfg get --profile test veid
```

- **Utilização**:

```sh
x bwh --cfg get <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

Definir variáveis para ficheiros de configuração


- **Exemplos**:

Define o valor da variável de perfil veid como o valor de veid e imprime o valor de veid na saída padrão

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **Utilização**:

```sh
x bwh --cfg var <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |
