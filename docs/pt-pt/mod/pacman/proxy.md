---
url: /pt-pt/mod/pacman/proxy.md
---
# x pacman proxy

Mostrar ou alterar o proxy atual usado pelo pacman

## Exemplos

Definir o proxy usado pelo pacman

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

Definir um proxy temporário válido apenas para o shell atual

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | Definir o proxy usado pelo pacman |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | Remover o proxy usado pelo pacman |
| [x pacman proxy try](#x-pacman-proxy-try) | Definir um proxy válido apenas para a shell atual |
| [x pacman proxy untry](#x-pacman-proxy-untry) | Remover um proxy válido apenas para a shell atual |
| [x pacman proxy run](#x-pacman-proxy-run) | Executar o código do proxy |


### x pacman proxy use

Definir o proxy usado pelo pacman


- **Utilização**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

Remover o proxy usado pelo pacman


- **Utilização**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

Definir um proxy válido apenas para a shell atual


- **Utilização**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

Remover um proxy válido apenas para a shell atual


- **Utilização**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

Executar o código do proxy


- **Utilização**:

```sh
x pacman proxy|--xproxy run
```