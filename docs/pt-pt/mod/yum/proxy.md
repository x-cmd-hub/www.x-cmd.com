---
url: /pt-pt/mod/yum/proxy.md
---
# x yum proxy

Mostrar ou alterar o proxy atual usado pelo yum

## Exemplos

Definir o proxy usado pelo yum

```sh
x yum proxy use http://127.0.0.1:8234
```

Definir um proxy temporário válido apenas para o shell atual

```sh
x yum proxy try http://127.0.0.1:8234
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | Definir o proxy usado pelo yum |
| [x yum proxy unuse](#x-yum-proxy-unuse) | Remover o proxy usado pelo yum |
| [x yum proxy try](#x-yum-proxy-try) | Definir um proxy válido apenas para a shell atual |
| [x yum proxy untry](#x-yum-proxy-untry) | Remover um proxy válido apenas para a shell atual |
| [x yum proxy run](#x-yum-proxy-run) | Executar o código do proxy |


### x yum proxy use

Definir o proxy usado pelo yum


- **Utilização**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

Remover o proxy usado pelo yum


- **Utilização**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

Definir um proxy válido apenas para a shell atual


- **Utilização**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

Remover um proxy válido apenas para a shell atual


- **Utilização**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

Executar o código do proxy


- **Utilização**:

```sh
x yum proxy|--xproxy run
```