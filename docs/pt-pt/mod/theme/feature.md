---
url: /pt-pt/mod/theme/feature.md
---
# x theme feature

Gerir os recursos do tema atual

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x theme feature use](#x-theme-feature-use) | Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal predefinido será alterado. |
| [x theme feature try](#x-theme-feature-try) | Definir o recurso de tema do ambiente de terminal atual |
| [x theme feature reload](#x-theme-feature-reload) | Recarregar a configuração de recursos do ambiente atual |
| [x theme feature cat](#x-theme-feature-cat) | Apresentar o ficheiro de configuração global de recursos |
| [x theme feature get](#x-theme-feature-get) | Obter o valor do recurso especificado no ambiente atual |


### x theme feature use

Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal predefinido será alterado.



::: tip Ao personalizar um tópico de símbolos, o formato do símbolo é (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP pode ser qualquer carácter individual
por ex. symbol --custom /$/$/%/
:::


- **Exemplos**:

Definir o recurso global do tema para ativar os recursos transitórios por defeito

```sh
x theme feature use transient_enable always
```

Definir o recurso global do tema para desativar os recursos transitórios por defeito

```sh
x theme feature use transient_enable never
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature use transient_enable](#x-theme-feature-use-transient-enable) | Ativar o recurso transitório |
| [x theme feature use transient_cwd](#x-theme-feature-use-transient-cwd) | Ativar o recurso cwd transitório, e haverá prompts em diretórios diferentes. |
| [x theme feature use transient_time](#x-theme-feature-use-transient-time) | Ativar o recurso cwd transitório, e a hora será apresentada no ps1 transitório |
| [x theme feature use symbol](#x-theme-feature-use-symbol) | Selecionar o recurso de símbolos |
| [x theme feature use emoji](#x-theme-feature-use-emoji) | Selecionar o recurso de emoji |
| [x theme feature use zshplugin](#x-theme-feature-use-zshplugin) | Carregar os plugins zsh predefinidos (zsh-syntax-highlighting, zsh-autosuggestions, zsh-config) |
| [x theme feature use exectime](#x-theme-feature-use-exectime) | Registar o tempo de execução do comando, apenas parte dos temas suporta este recurso |


### x theme feature use transient_enable

Ativar o recurso transitório


- **Utilização**:

```sh
x theme feature use transient_enable <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_cwd

Ativar o recurso cwd transitório, e haverá prompts em diretórios diferentes.


- **Utilização**:

```sh
x theme feature use transient_cwd <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_time

Ativar o recurso cwd transitório, e a hora será apresentada no ps1 transitório


- **Utilização**:

```sh
x theme feature use transient_time <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use symbol

Selecionar o recurso de símbolos


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature use symbol --topic](#x-theme-feature-use-symbol-topic) | Selecionar um tópico de símbolos existente |
| [x theme feature use symbol --custom](#x-theme-feature-use-symbol-custom) | Tópico de símbolos personalizado |


### x theme feature use symbol --topic

Selecionar um tópico de símbolos existente


- **Utilização**:

```sh
x theme feature use symbol --topic|-t <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do tópico<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature use symbol --custom

Tópico de símbolos personalizado


- **Utilização**:

```sh
x theme feature use symbol --custom|-c <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | cadeia de símbolo |


### x theme feature use emoji

Selecionar o recurso de emoji


- **Exemplos**:

Usar o emoji de café para o tema atual

```sh
x theme feature try emoji ☕
```

Usar o curl para obter o emoji do tempo para o tema atual

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Utilização**:

```sh
x theme feature use emoji [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Emoji personalizado<br>`undefined` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature use emoji --topic](#x-theme-feature-use-emoji-topic) | Selecionar um tópico de emoji existente |


### x theme feature use emoji --topic

Selecionar um tópico de emoji existente


- **Utilização**:

```sh
x theme feature use emoji --topic|-t <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do tópico |


### x theme feature use zshplugin

Carregar os plugins zsh predefinidos (zsh-syntax-highlighting, zsh-autosuggestions, zsh-config)


- **Utilização**:

```sh
x theme feature use zshplugin <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use exectime

Registar o tempo de execução do comando, apenas parte dos temas suporta este recurso


- **Utilização**:

```sh
x theme feature use exectime <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try

Definir o recurso de tema do ambiente de terminal atual



::: tip Ao personalizar um tópico de símbolos, o formato do símbolo é (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP pode ser qualquer carácter individual
por ex. symbol --custom /$/$/%/
:::


- **Exemplos**:

Definir o tema do ambiente de terminal atual. O recurso transitório está ativado por defeito.

```sh
x theme feature try transient_enable always
```

Definir o tema do ambiente de terminal atual. O recurso transitório está desativado por defeito.

```sh
x theme feature try transient_enable never
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature try transient_enable](#x-theme-feature-try-transient-enable) | Ativar o recurso transitório |
| [x theme feature try transient_cwd](#x-theme-feature-try-transient-cwd) | Ativar o recurso cwd transitório, e haverá prompts em diretórios diferentes. |
| [x theme feature try transient_time](#x-theme-feature-try-transient-time) | Ativar o recurso cwd transitório, e a hora será apresentada no ps1 transitório |
| [x theme feature try symbol](#x-theme-feature-try-symbol) | Selecionar o recurso de símbolos |
| [x theme feature try emoji](#x-theme-feature-try-emoji) | Selecionar o recurso de emoji |
| [x theme feature try zshplugin](#x-theme-feature-try-zshplugin) | Carregar os plugins zsh predefinidos (zsh-syntax-highlighting, zsh-autosuggestions, zsh-config) |
| [x theme feature try exectime](#x-theme-feature-try-exectime) | Registar o tempo de execução do comando, apenas parte dos temas suporta este recurso |


### x theme feature try transient_enable

Ativar o recurso transitório


- **Utilização**:

```sh
x theme feature try transient_enable <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_cwd

Ativar o recurso cwd transitório, e haverá prompts em diretórios diferentes.


- **Utilização**:

```sh
x theme feature try transient_cwd <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_time

Ativar o recurso cwd transitório, e a hora será apresentada no ps1 transitório


- **Utilização**:

```sh
x theme feature try transient_time <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try symbol

Selecionar o recurso de símbolos


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature try symbol --topic](#x-theme-feature-try-symbol-topic) | Selecionar um tópico de símbolos existente |
| [x theme feature try symbol --custom](#x-theme-feature-try-symbol-custom) | Tópico de símbolos personalizado |


### x theme feature try symbol --topic

Selecionar um tópico de símbolos existente


- **Utilização**:

```sh
x theme feature try symbol --topic|-t <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do tópico<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature try symbol --custom

Tópico de símbolos personalizado


- **Utilização**:

```sh
x theme feature try symbol --custom|-c <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | cadeia de símbolo |


### x theme feature try emoji

Selecionar o recurso de emoji


- **Exemplos**:

Usar o emoji de café para o tema atual

```sh
x theme feature try emoji ☕
```

Usar o curl para obter o emoji do tempo para o tema atual

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Utilização**:

```sh
x theme feature try emoji [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Emoji personalizado<br>`undefined` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x theme feature try emoji --topic](#x-theme-feature-try-emoji-topic) | Selecionar um tópico de emoji existente |


### x theme feature try emoji --topic

Selecionar um tópico de emoji existente


- **Utilização**:

```sh
x theme feature try emoji --topic|-t <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do tópico |


### x theme feature try zshplugin

Carregar os plugins zsh predefinidos (zsh-syntax-highlighting, zsh-autosuggestions, zsh-config)


- **Utilização**:

```sh
x theme feature try zshplugin <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try exectime

Registar o tempo de execução do comando, apenas parte dos temas suporta este recurso


- **Utilização**:

```sh
x theme feature try exectime <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature reload

Recarregar a configuração de recursos do ambiente atual


- **Utilização**:

```sh
x theme feature reload
```

### x theme feature cat

Apresentar o ficheiro de configuração global de recursos


- **Utilização**:

```sh
x theme feature cat
```

### x theme feature get

Obter o valor do recurso especificado no ambiente atual


- **Utilização**:

```sh
x theme feature get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | funcionalidade<br>`transient_enable` &#124; `transient_cwd` &#124; `transient_time` &#124; `symbol` &#124; `emoji` ... |
