---
url: /pt-br/mod/pip.md
---
# x pip

Comando pip aprimorado


::: info Estende as opções do 'pip'.
Veja o site oficial https://pip.pypa.io/en/stable/.

Veja `x pip help` para mais informações.
:::


## Uso

```sh
x pip [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende subcomandos ou opções do `pip` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | Use a interface interativa para selecionar quais aplicativos instalar |
| [x pip install](#x-pip-install) | Instalar pacotes |
| [x pip audit](#x-pip-audit) | Verificar o ambiente Python em busca de pacotes com vulnerabilidades conhecidas |


### x pip --nv

Use a interface interativa para selecionar quais aplicativos instalar


- **Uso**:

```sh
x pip --nv
```

### x pip install

Instalar pacotes


- **Uso**:

```sh
x pip install <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do aplicativo |


### x pip audit

Verificar o ambiente Python em busca de pacotes com vulnerabilidades conhecidas


- **Uso**:

```sh
x pip audit
```