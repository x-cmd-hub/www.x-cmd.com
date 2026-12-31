---
url: /pt-br/mod/top.md
---
# x top

Exibe informações de processos em tempo real com uma interface de usuário interativa aprimorada.

Usa automaticamente bottom (btm) para melhor visualização quando disponível.

Recorre ao comando top do sistema em ambientes não TTY.


::: tip No modo interativo, o bottom será baixado automaticamente. Se quiser desinstalá-lo, você pode usar o comando 'x env gc bottom'.
Para mais informações sobre o bottom, acesse https://x-cmd.com/pkg/bottom
:::


## Exemplo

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

Exemplo: Verificar se a saída está sendo canalizada e recorrer ao top do sistema

```sh
echo test | x top
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x top btm](/pt-br/mod/top/btm.md) | Iniciar o visualizador de processos bottom |
| [x top --](/pt-br/mod/top/--.md) | Executar diretamente o comando top do sistema |
