---
url: /pt-pt/mod/apt/proxy.md
---
# x apt proxy

Mostrar ou alterar o proxy atual usado pelo apt

## Exemplos

Definir o proxy usado pelo apt

```sh
x apt proxy use http://127.0.0.1:8234
```

Definir um proxy temporário válido apenas para a Shell atual

```sh
x apt proxy try http://127.0.0.1:8234
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | Definir o proxy usado pelo apt |
| [x apt proxy unuse](#x-apt-proxy-unuse) | Remover o proxy usado pelo apt |
| [x apt proxy try](#x-apt-proxy-try) | Definir um proxy válido apenas para a Shell atual |
| [x apt proxy untry](#x-apt-proxy-untry) | Remover um proxy válido apenas para a Shell atual |
| [x apt proxy run](#x-apt-proxy-run) | Executar o código do proxy |


### x apt proxy use

Definir o proxy usado pelo apt


- **Utilização**:

```sh
x apt proxy use
```

### x apt proxy unuse

Remover o proxy usado pelo apt


- **Utilização**:

```sh
x apt proxy unuse
```

### x apt proxy try

Definir um proxy válido apenas para a Shell atual


- **Utilização**:

```sh
x apt proxy try
```

### x apt proxy untry

Remover um proxy válido apenas para a Shell atual


- **Utilização**:

```sh
x apt proxy untry
```

### x apt proxy run

Executar o código do proxy


- **Utilização**:

```sh
x apt proxy run
```