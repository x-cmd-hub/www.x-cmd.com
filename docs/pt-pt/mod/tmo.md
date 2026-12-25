---
url: /pt-pt/mod/tmo.md
---
# x tmo

O módulo `tmo` executa um comando com um tempo limite especificado. Após o tempo limite, o processo de destino e todos os seus processos filhos são terminados à força.

## Exemplos

Tempo limite após 10 segundos, interrompe o sleep 5

```sh
x tmo 10 sleep 5
```

## Utilização

```sh
x tmo
```