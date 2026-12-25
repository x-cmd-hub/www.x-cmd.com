---
url: /pt-pt/mod/apk/proxy.md
---
# x apk proxy

Mostrar ou alterar o proxy atual usado pelo apk

## Exemplos

Definir o proxy usado pelo apk

```sh
x apk proxy use http://127.0.0.1:8234
```

Definir um proxy temporário válido apenas para a Shell atual (prioridade superior à de use)

```sh
x apk proxy try http://127.0.0.1:8234
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | Definir o proxy usado pelo apk |
| [x apk proxy unuse](#x-apk-proxy-unuse) | Remover o proxy usado pelo apk |
| [x apk proxy try](#x-apk-proxy-try) | Definir um proxy válido apenas para a Shell atual |
| [x apk proxy untry](#x-apk-proxy-untry) | Remover um proxy válido apenas para a Shell atual |
| [x apk proxy run](#x-apk-proxy-run) | Executar o código do proxy |


### x apk proxy use

Definir o proxy usado pelo apk


- **Utilização**:

```sh
x apk proxy use
```

### x apk proxy unuse

Remover o proxy usado pelo apk


- **Utilização**:

```sh
x apk proxy unuse
```

### x apk proxy try

Definir um proxy válido apenas para a Shell atual


- **Utilização**:

```sh
x apk proxy try
```

### x apk proxy untry

Remover um proxy válido apenas para a Shell atual


- **Utilização**:

```sh
x apk proxy untry
```

### x apk proxy run

Executar o código do proxy


- **Utilização**:

```sh
x apk proxy run
```