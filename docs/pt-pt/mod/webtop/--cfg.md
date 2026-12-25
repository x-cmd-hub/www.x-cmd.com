---
url: /pt-pt/mod/webtop/--cfg.md
---
# x webtop --cfg

Gestão de configuração

## Exemplos

Configurar o ambiente de sistema Ubuntu e o ambiente de trabalho KDE predefinido

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

Ver todas as configurações

```sh
x webtop --cfg cat
```

## Utilização

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | Item de configuração de saída |
| [x webtop --cfg set](#x-webtop-cfg-set) | Definir a configuração de arranque do contentor Webtop |
| [x webtop --cfg get](#x-webtop-cfg-get) | Mostrar a configuração do webtop |


### x webtop --cfg cat

Item de configuração de saída


- **Utilização**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

Definir a configuração de arranque do contentor Webtop


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | ambiente do sistema |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | ambiente de trabalho |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | fuso horário |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | localidade (usada para controlar o idioma predefinido) |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | utilizador de autenticação básica HTTP, abc é o predefinido. |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | palavra-passe de autenticação básica HTTP, abc é a predefinida. Se não for definida, não haverá autenticação |


### x webtop --cfg set os=

ambiente do sistema


- **Utilização**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

ambiente de trabalho


- **Utilização**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

fuso horário


- **Utilização**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

localidade (usada para controlar o idioma predefinido)


- **Utilização**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

utilizador de autenticação básica HTTP, abc é o predefinido.


- **Utilização**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

palavra-passe de autenticação básica HTTP, abc é a predefinida. Se não for definida, não haverá autenticação


- **Utilização**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

Mostrar a configuração do webtop


- **Utilização**:

```sh
x webtop --cfg|cfg get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave de configuração<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
