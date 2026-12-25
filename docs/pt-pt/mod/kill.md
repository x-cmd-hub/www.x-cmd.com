---
url: /pt-pt/mod/kill.md
---
# x kill

Comando kill melhorado com terminação recursiva de processos, terminação por porta, listagem de sinais e muito mais

## Exemplos

Mostrar todos os sinais disponíveis no sistema atual usando uma TUI

```sh
x kill -l
```

Listar todos os sinais em formato JSON

```sh
x kill -l --json
```

Terminar todos os processos que estão à escuta nas portas 80 e 443

```sh
x kill byport
```

Cuidado: terminar recursivamente o processo 1234 e todos os seus processos filhos

```sh
x kill tree 1234
```

Cuidado: terminar recursivamente o processo 1234 com o sinal KILL

```sh
x kill tree -s KILL 1234
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x kill --ls](/pt-pt/mod/kill/--ls.md) | Listar os sinais disponíveis |
| [x kill byport](/pt-pt/mod/kill/byport.md) | Terminar processos por porta (atualmente suporta apenas as portas 80/443) |
| [x kill byfp](/pt-pt/mod/kill/byfp.md) | Terminar processos após a verificação da impressão digital |
| [x kill tree](/pt-pt/mod/kill/tree.md) | Terminar recursivamente o processo e todos os seus processos filhos |
