---
url: /pt-pt/mod/pip.md
---
# x pip

Comando pip melhorado


::: info Estende as opções do 'pip'.
Vê o site oficial https://pip.pypa.io/en/stable/.

Vê `x pip help` para mais informações.
:::


## Utilização

```sh
x pip [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende subcomandos ou opções do `pip` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | Usa a interface interativa para selecionar as aplicações a instalar |
| [x pip install](#x-pip-install) | Instalar pacotes |
| [x pip audit](#x-pip-audit) | Verificar o ambiente Python à procura de pacotes com vulnerabilidades conhecidas |


### x pip --nv

Usa a interface interativa para selecionar as aplicações a instalar


- **Utilização**:

```sh
x pip --nv
```

### x pip install

Instalar pacotes


- **Utilização**:

```sh
x pip install <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da aplicação |


### x pip audit

Verificar o ambiente Python à procura de pacotes com vulnerabilidades conhecidas


- **Utilização**:

```sh
x pip audit
```