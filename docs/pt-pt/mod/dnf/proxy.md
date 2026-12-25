---
url: /pt-pt/mod/dnf/proxy.md
---
# x dnf proxy

Apresentar ou alterar o proxy atual usado pelo dnf

## Exemplos

Definir o proxy usado pelo dnf

```sh
x dnf proxy use http://127.0.0.1:8234
```

Definir um proxy temporário válido apenas para a shell atual (tem prioridade sobre use)

```sh
x dnf proxy try http://127.0.0.1:8234
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | Definir o proxy usado pelo dnf |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | Remover o proxy usado pelo dnf |
| [x dnf proxy try](#x-dnf-proxy-try) | Definir um proxy válido apenas para a shell atual |
| [x dnf proxy untry](#x-dnf-proxy-untry) | Remover um proxy válido apenas para a shell atual |
| [x dnf proxy run](#x-dnf-proxy-run) | Executar o código do proxy |


### x dnf proxy use

Definir o proxy usado pelo dnf


- **Utilização**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

Remover o proxy usado pelo dnf


- **Utilização**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

Definir um proxy válido apenas para a shell atual


- **Utilização**:

```sh
x dnf proxy try
```

### x dnf proxy untry

Remover um proxy válido apenas para a shell atual


- **Utilização**:

```sh
x dnf proxy untry
```

### x dnf proxy run

Executar o código do proxy


- **Utilização**:

```sh
x dnf proxy run
```