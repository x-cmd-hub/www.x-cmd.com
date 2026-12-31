---
url: /pt-br/mod/theme/feature.md
---
# x theme feature

Gerenciar os recursos do tema atual

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x theme feature use](#x-theme-feature-use) | Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal padrão será alterado. |
| [x theme feature try](#x-theme-feature-try) | Definir o recurso de tema do ambiente de terminal atual |
| [x theme feature reload](#x-theme-feature-reload) | Recarregar a configuração de recursos do ambiente atual |
| [x theme feature cat](#x-theme-feature-cat) | Exibir o arquivo de configuração global de recursos |
| [x theme feature get](#x-theme-feature-get) | Obter o valor do recurso especificado no ambiente atual |


### x theme feature use

Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal padrão será alterado.



::: tip Ao personalizar um tópico de símbolos, o formato do símbolo é (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP pode ser qualquer caractere individual
por ex. symbol --custom /$/$/%/
:::


- **Exemplo**:

Definir o recurso global do tema para habilitar os recursos transitórios por padrão

```sh
x theme feature use transient_enable always
```

Definir o recurso global do tema para desabilitar os recursos transitórios por padrão

```sh
x theme feature use transient_enable never
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature use transient_enable](#x-theme-feature-use-transient-enable) | Ativar o recurso transitório |
| [x theme feature use transient_cwd](#x-theme-feature-use-transient-cwd) | Ativar o recurso cwd transitório, e haverá prompts em diretórios diferentes. |
| [x theme feature use transient_time](#x-theme-feature-use-transient-time) | Ativar o recurso cwd transitório, e o tempo será exibido no ps1 transitório |
| [x theme feature use symbol](#x-theme-feature-use-symbol) | Selecionar o recurso de símbolos |
| [x theme feature use emoji](#x-theme-feature-use-emoji) | Selecionar o recurso de emoji |
| [x theme feature use zshplugin](#x-theme-feature-use-zshplugin) | Carregar os plugins zsh padrão (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature use exectime](#x-theme-feature-use-exectime) | Registrar o tempo de execução do comando, apenas parte dos temas suporta este recurso |


### x theme feature use transient_enable

Ativar o recurso transitório


- **Uso**:

```sh
x theme feature use transient_enable <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_cwd

Ativar o recurso cwd transitório, e haverá prompts em diretórios diferentes.


- **Uso**:

```sh
x theme feature use transient_cwd <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_time

Ativar o recurso cwd transitório, e o tempo será exibido no ps1 transitório


- **Uso**:

```sh
x theme feature use transient_time <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use symbol

Selecionar o recurso de símbolos


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature use symbol --topic](#x-theme-feature-use-symbol-topic) | Selecionar um tópico de símbolos existente |
| [x theme feature use symbol --custom](#x-theme-feature-use-symbol-custom) | Tópico de símbolos personalizado |


### x theme feature use symbol --topic

Selecionar um tópico de símbolos existente


- **Uso**:

```sh
x theme feature use symbol --topic|-t <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do tópico<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature use symbol --custom

Tópico de símbolos personalizado


- **Uso**:

```sh
x theme feature use symbol --custom|-c <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | string de símbolo |


### x theme feature use emoji

Selecionar o recurso de emoji


- **Exemplo**:

Usar o emoji de café para o tema atual

```sh
x theme feature try emoji ☕
```

Usar o curl para obter o emoji do tempo para o tema atual

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Uso**:

```sh
x theme feature use emoji [SUB_COMMAND] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Emoji personalizado<br>`undefined` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature use emoji --topic](#x-theme-feature-use-emoji-topic) | Selecionar um tópico de emoji existente |


### x theme feature use emoji --topic

Selecionar um tópico de emoji existente


- **Uso**:

```sh
x theme feature use emoji --topic|-t <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do tópico |


### x theme feature use zshplugin

Carregar os plugins zsh padrão (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Uso**:

```sh
x theme feature use zshplugin <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use exectime

Registrar o tempo de execução do comando, apenas parte dos temas suporta este recurso


- **Uso**:

```sh
x theme feature use exectime <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try

Definir o recurso de tema do ambiente de terminal atual



::: tip Ao personalizar um tópico de símbolos, o formato do símbolo é (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP pode ser qualquer caractere individual
por ex. symbol --custom /$/$/%/
:::


- **Exemplo**:

Definir o tema do ambiente de terminal atual. O recurso transitório está habilitado por padrão.

```sh
x theme feature try transient_enable always
```

Definir o tema do ambiente de terminal atual. O recurso transitório está desabilitado por padrão.

```sh
x theme feature try transient_enable never
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature try transient_enable](#x-theme-feature-try-transient-enable) | Ativar o recurso transitório |
| [x theme feature try transient_cwd](#x-theme-feature-try-transient-cwd) | Ativar o recurso cwd transitório, e haverá prompts em diretórios diferentes. |
| [x theme feature try transient_time](#x-theme-feature-try-transient-time) | Ativar o recurso cwd transitório, e o tempo será exibido no ps1 transitório |
| [x theme feature try symbol](#x-theme-feature-try-symbol) | Selecionar o recurso de símbolos |
| [x theme feature try emoji](#x-theme-feature-try-emoji) | Selecionar o recurso de emoji |
| [x theme feature try zshplugin](#x-theme-feature-try-zshplugin) | Carregar os plugins zsh padrão (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature try exectime](#x-theme-feature-try-exectime) | Registrar o tempo de execução do comando, apenas parte dos temas suporta este recurso |


### x theme feature try transient_enable

Ativar o recurso transitório


- **Uso**:

```sh
x theme feature try transient_enable <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_cwd

Ativar o recurso cwd transitório, e haverá prompts em diretórios diferentes.


- **Uso**:

```sh
x theme feature try transient_cwd <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_time

Ativar o recurso cwd transitório, e o tempo será exibido no ps1 transitório


- **Uso**:

```sh
x theme feature try transient_time <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try symbol

Selecionar o recurso de símbolos


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature try symbol --topic](#x-theme-feature-try-symbol-topic) | Selecionar um tópico de símbolos existente |
| [x theme feature try symbol --custom](#x-theme-feature-try-symbol-custom) | Tópico de símbolos personalizado |


### x theme feature try symbol --topic

Selecionar um tópico de símbolos existente


- **Uso**:

```sh
x theme feature try symbol --topic|-t <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do tópico<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature try symbol --custom

Tópico de símbolos personalizado


- **Uso**:

```sh
x theme feature try symbol --custom|-c <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | string de símbolo |


### x theme feature try emoji

Selecionar o recurso de emoji


- **Exemplo**:

Usar o emoji de café para o tema atual

```sh
x theme feature try emoji ☕
```

Usar o curl para obter o emoji do tempo para o tema atual

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Uso**:

```sh
x theme feature try emoji [SUB_COMMAND] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Emoji personalizado<br>`undefined` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature try emoji --topic](#x-theme-feature-try-emoji-topic) | Selecionar um tópico de emoji existente |


### x theme feature try emoji --topic

Selecionar um tópico de emoji existente


- **Uso**:

```sh
x theme feature try emoji --topic|-t <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do tópico |


### x theme feature try zshplugin

Carregar os plugins zsh padrão (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Uso**:

```sh
x theme feature try zshplugin <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try exectime

Registrar o tempo de execução do comando, apenas parte dos temas suporta este recurso


- **Uso**:

```sh
x theme feature try exectime <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature reload

Recarregar a configuração de recursos do ambiente atual


- **Uso**:

```sh
x theme feature reload
```

### x theme feature cat

Exibir o arquivo de configuração global de recursos


- **Uso**:

```sh
x theme feature cat
```

### x theme feature get

Obter o valor do recurso especificado no ambiente atual


- **Uso**:

```sh
x theme feature get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | recurso<br>`transient_enable` &#124; `transient_cwd` &#124; `transient_time` &#124; `symbol` &#124; `emoji` ... |
