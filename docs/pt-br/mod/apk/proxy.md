---
url: /pt-br/mod/apk/proxy.md
---
# x apk proxy

Exibir ou alterar o proxy atual usado pelo apk

## Exemplo

Definir o proxy usado pelo apk

```sh
x apk proxy use http://127.0.0.1:8234
```

Definir um proxy temporário válido apenas para o Shell atual (prioridade maior que use)

```sh
x apk proxy try http://127.0.0.1:8234
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | Definir o proxy usado pelo apk |
| [x apk proxy unuse](#x-apk-proxy-unuse) | Remover o proxy usado pelo apk |
| [x apk proxy try](#x-apk-proxy-try) | Definir um proxy válido apenas para o Shell atual |
| [x apk proxy untry](#x-apk-proxy-untry) | Remover um proxy válido apenas para o Shell atual |
| [x apk proxy run](#x-apk-proxy-run) | Executar o código do proxy |


### x apk proxy use

Definir o proxy usado pelo apk


- **Uso**:

```sh
x apk proxy use
```

### x apk proxy unuse

Remover o proxy usado pelo apk


- **Uso**:

```sh
x apk proxy unuse
```

### x apk proxy try

Definir um proxy válido apenas para o Shell atual


- **Uso**:

```sh
x apk proxy try
```

### x apk proxy untry

Remover um proxy válido apenas para o Shell atual


- **Uso**:

```sh
x apk proxy untry
```

### x apk proxy run

Executar o código do proxy


- **Uso**:

```sh
x apk proxy run
```