---
url: /pt-br/mod/kill.md
---
# x kill

Comando kill aprimorado com encerramento recursivo de processos, encerramento por porta, listagem de sinais e muito mais

## Exemplo

Exibir todos os sinais disponíveis no sistema atual usando uma TUI

```sh
x kill -l
```

Listar todos os sinais em formato JSON

```sh
x kill -l --json
```

Encerrar todos os processos que estão escutando nas portas 80 e 443

```sh
x kill byport
```

Cuidado: encerrar recursivamente o processo 1234 e todos os seus processos filhos

```sh
x kill tree 1234
```

Cuidado: encerrar recursivamente o processo 1234 com o sinal KILL

```sh
x kill tree -s KILL 1234
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x kill --ls](/pt-br/mod/kill/--ls.md) | Listar os sinais disponíveis |
| [x kill byport](/pt-br/mod/kill/byport.md) | Encerrar processos por porta (atualmente suporta apenas as portas 80/443) |
| [x kill byfp](/pt-br/mod/kill/byfp.md) | Encerrar processos após a verificação da impressão digital |
| [x kill tree](/pt-br/mod/kill/tree.md) | Encerrar recursivamente o processo e todos os seus processos filhos |
