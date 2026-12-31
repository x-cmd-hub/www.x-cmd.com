---
url: /pt-br/mod/webtop/--cfg.md
---
# x webtop --cfg

Gerenciamento de configuração

## Exemplo

Configurar o ambiente de sistema Ubuntu e o ambiente de desktop KDE padrão

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

Ver todas as configurações

```sh
x webtop --cfg cat
```

## Uso

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | Item de configuração de saída |
| [x webtop --cfg set](#x-webtop-cfg-set) | Definir a configuração de inicialização do contêiner Webtop |
| [x webtop --cfg get](#x-webtop-cfg-get) | Exibir a configuração do webtop |


### x webtop --cfg cat

Item de configuração de saída


- **Uso**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

Definir a configuração de inicialização do contêiner Webtop


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | ambiente do sistema |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | ambiente de área de trabalho |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | fuso horário |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | localidade (usada para controlar o idioma padrão) |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | usuário de autenticação básica HTTP, abc é o padrão. |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | senha de autenticação básica HTTP, abc é o padrão. Se não definida, não haverá autenticação |


### x webtop --cfg set os=

ambiente do sistema


- **Uso**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

ambiente de área de trabalho


- **Uso**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

fuso horário


- **Uso**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

localidade (usada para controlar o idioma padrão)


- **Uso**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

usuário de autenticação básica HTTP, abc é o padrão.


- **Uso**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

senha de autenticação básica HTTP, abc é o padrão. Se não definida, não haverá autenticação


- **Uso**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

Exibir a configuração do webtop


- **Uso**:

```sh
x webtop --cfg|cfg get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave de configuração<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
