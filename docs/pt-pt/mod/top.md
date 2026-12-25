---
url: /pt-pt/mod/top.md
---
# x top

Apresenta informações de processos em tempo real com uma interface de utilizador interativa melhorada.

Usa automaticamente o bottom (btm) para melhor visualização quando disponível.

Recorre ao comando top do sistema em ambientes não TTY.


::: tip No modo interativo, o bottom é descarregado automaticamente. Se quiseres desinstalá-lo, podes usar o comando 'x env gc bottom'.
Para mais informações sobre o bottom, visita https://x-cmd.com/pkg/bottom
:::


## Exemplos

Exemplo: Iniciar o visualizador de processos interativo com o bottom

```sh
x top
```

Exemplo: Iniciar explicitamente o visualizador de processos bottom

```sh
x top btm
```

Exemplo: Executar diretamente o comando top do sistema

```sh
x top --
```

Exemplo: Iniciar o bottom no modo básico

```sh
x top btm --basic
```

Exemplo: Verificar se a saída está a ser encaminhada por pipe e recorrer ao top do sistema

```sh
echo test | x top
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x top btm](/pt-pt/mod/top/btm.md) | Iniciar o visualizador de processos bottom |
| [x top --](/pt-pt/mod/top/--.md) | Executar diretamente o comando top do sistema |
